---
title: "Pivoting, Tunneling e Port Forwarding"
date: 2026-12-03
description: "Aqui eu conto um tópico que achei super interessante e que tem muito a ver com redes: Pivoting, Tunneling & Port Forwarding"
tags: ["pivoting", "tunneling", "port forwarding"]
---

## Ferramentas

| Ferramenta | Uso |
|---|---|
| `ssh` | Port forwarding local, remoto e dinâmico (SOCKS) |
| `proxychains` | Faz ferramentas comuns passarem por um proxy SOCKS/HTTP |
| `ligolo-ng` | Túnel via interface TUN: roteia para a rede interna como se fosse uma VPN |
| `chisel` | Túnel/SOCKS sobre HTTP, útil quando não há SSH no pivô |
| `socat` / `ncat` | Relays simples de porta, sem precisar de SSH |
| `sshuttle` | Cria uma "VPN" sobre SSH, sem subir binário no pivô |

## Introdução

Primeiro, por que usar essas técnicas? Bom, num pentest, raramente obtemos acesso à máquina que queremos logo de cara. Normalmente é um processo de ir de máquina em máquina (movimento lateral) até chegar lá. Vamos supor que comprometemos uma máquina X e queremos chegar na máquina Z, mas percebemos que esse host está em outro segmento da rede e, por isso, é inacessível diretamente para nós. É aí que entram essas técnicas: usar a máquina X como ponte.

### O cenário usado neste artigo

Todos os exemplos usam a mesma topologia:

```
  Atacante                  Pivô (Web Server)                 Rede interna
 10.50.0.5   ───────►   10.50.0.20 | 10.200.0.5   ───────►   10.200.0.0/24
 (Kali)                  (duas interfaces)                  (ex: 10.200.0.10 → DC/AD)
```

- O atacante alcança o pivô, mas **não** alcança a rede `10.200.0.0/24`.
- O pivô tem uma interface em cada rede, então ele alcança as duas.

## Sobre os termos

### Pivoting

É um conceito parecido com *lateral movement*, mas aqui o movimento atravessa um **segmento diferente da rede**. Por exemplo, ir do host A, um Web Server exposto, para o host B, na rede interna onde está o AD. Por isso, é um pouco mais complexo que um movimento lateral comum.

### Tunneling

É encapsular um protocolo dentro de outro, por exemplo TCP dentro de SSH ou TCP dentro de HTTP. O objetivo principal é **alcançar serviços que você não alcançaria** e passar por regras de firewall (ex.: só a porta 22 ou a 443 liberada). A furtividade vem junto como bônus já que o tráfego parece um protocolo legítimo.

### Port Forwarding

Redirecionar uma porta específica: o que chegar na porta X aqui vai para `host:porta Y` lá. É uma relação **um-para-um**.

### Proxy (SOCKS)

Encaminha conexões para **qualquer destino que o cliente pedir**. É uma relação **um-para-muitos**: com um único proxy você alcança a rede inteira.

## Enumeração

Vamos supor que você acabou de comprometer o Web Server exposto e suspeita que existem redes e serviços não expostos. O primeiro passo é descobrir o que o pivô enxerga.

**Interfaces e rotas.** Elas mostram em quais redes o pivô está:

```bash
# Linux
ip a
ip route

# Windows
ipconfig /all
route print
```

**Hosts já conhecidos pelo pivô.** Esses comandos não geram tráfego nenhum:

```bash
arp -a              # tabela ARP (Linux e Windows)
cat /etc/hosts      # Linux
type C:\Windows\System32\drivers\etc\hosts   # Windows
ss -tunap           # conexões ativas (Linux)
netstat -ano        # conexões ativas (Windows)
```

**Ping sweep.** 

O objetivo aqui é mandar ping para cada endereço de uma faixa de IPs, um por um, para descobrir quais hosts estão ligados e respondendo.

```bash
# Linux (Bash)
for i in {1..254}; do ping -c 1 -W 1 10.200.0.$i | grep "bytes from" & done; wait
```

```cmd
:: Windows (cmd)
for /L %i in (1,1,254) do @ping -n 1 -w 100 10.200.0.%i | find "TTL="
```

> ⚠️ É importante avisar que hosts Windows bloqueiam ICMP por padrão. Então a falta de resposta **não** significa que o host não exista!

**Scan de portas sem nmap**, usando só o Bash:

```bash
for p in 22 80 135 139 443 445 3389 5985; do
  timeout 1 bash -c "echo > /dev/tcp/10.200.0.10/$p" 2>/dev/null && echo "porta $p aberta"
done
```

## Proxy com proxychains

Quando você cria um proxy SOCKS (via SSH, Chisel, Metasploit...), precisa fazer as suas ferramentas usarem esse proxy. O mais usado para isso é o **proxychains**.

Edite o arquivo de configuração. Nas versões atuais do Kali ele é o `/etc/proxychains4.conf`; em versões antigas, `/etc/proxychains.conf`.

```ini
# Escolha UM dos modos:
dynamic_chain     # pula proxies que estiverem fora do ar
#strict_chain     # usa todos, na ordem; se um cair, tudo cai

proxy_dns         # resolve DNS através do proxy também

[ProxyList]
# socks4 127.0.0.1 9050    <- comente essa linha padrão (é do Tor)
socks5 127.0.0.1 1080
```

A porta do `[ProxyList]` tem que ser **a mesma** que você usar no túnel (`-D 1080`, Chisel etc.).

Depois, é só colocar `proxychains` na frente do comando:

```bash
proxychains curl http://10.200.0.10
proxychains nmap -sT -Pn -p 22,80,445,3389 10.200.0.10
```

> ⚠️ **Nmap via proxy precisa de `-sT -Pn`.** Um proxy SOCKS só repassa conexões TCP completas. Por isso **não** funcionam pelo proxychains:
> - SYN scan (`-sS`)
> - ping de descoberta (ICMP)
> - UDP
>
> Use `-sT` (connect scan) e `-Pn` (pula a descoberta). Também é lento, então limite as portas.

Também dá para criar um perfil SOCKS no **FoxyProxy**, o que é bem útil para acessar aplicações web internas pelo navegador. Por ser uma extensão de navegador, é mais situacional.

## SSH: o canivete suíço

O SSH é a ferramenta central das técnicas cobertas aqui. Duas flags aparecem em todos os exemplos:

- `-N`: não executa nenhum comando remoto, só mantém o túnel.
- `-f`: manda o SSH para segundo plano depois de autenticar.

### Local port forwarding (-L)

Abre uma porta **na sua máquina** que leva até um `host:porta` alcançável pelo pivô.

Sintaxe: `-L porta_local:host_destino:porta_destino`

```bash
ssh -L 8000:10.200.0.10:80 user@10.50.0.20 -fN
```

Agora `http://127.0.0.1:8000` na sua máquina → `10.200.0.10:80`.

### Dynamic port forwarding (-D)

Cria um **proxy SOCKS** na sua máquina. Com ele, o proxychains passa a alcançar toda a rede interna via `127.0.0.1:1080`:

```bash
ssh -D 1080 user@10.50.0.20 -fN
```

### Remote / reverse port forwarding (-R)

Útil quando **você não consegue se conectar ao pivô**, mas o pivô consegue se conectar a você (ex.: o firewall bloqueia conexões de entrada). Quem inicia a conexão é o pivô, e a porta é aberta **na sua máquina**. Para isso, o seu `sshd` precisa estar rodando (`sudo systemctl start ssh`).

Na máquina pivô:

```bash
ssh -R 8000:10.200.0.10:80 kali@10.50.0.5 -i chave -fN
```

No atacante: `127.0.0.1:8000` → `10.200.0.10:80`.

A partir do OpenSSH 7.6 também existe o **SOCKS reverso**: basta passar só a porta.

```bash
ssh -R 1080 kali@10.50.0.5 -i chave -fN
```

Agora o `socks5 127.0.0.1 1080` do proxychains funciona no atacante, igual ao `-D`.

> ⚠️ **Cuidado com o `-R`:** você está deixando uma chave que dá acesso à **sua** máquina dentro de uma máquina comprometida. Boas práticas:
> - Gere uma chave descartável só para isso (`ssh-keygen -t ed25519 -f chave`).
> - De preferência, use um usuário dedicado sem shell.
> - Restrinja a chave no `~/.ssh/authorized_keys` do atacante (OpenSSH 7.8+):
>
> ```
> restrict,port-forwarding,permitlisten="8000",command="/bin/false" ssh-ed25519 AAAA...
> ```

### Saltando por vários pivôs (-J)

Se a rede interna tiver outra rede atrás dela, o `ProxyJump` encadeia os saltos:

```bash
ssh -J user@10.50.0.20 user@10.200.0.30 -D 1080 -fN
```

## Recomendação de ferramenta: ligolo-ng

O ligolo-ng acaba com a parte mais chata: configurar proxychains e montar túneis porta a porta. Ele cria uma **interface TUN** na sua máquina, e você adiciona rotas para a rede interna. Na prática, sua máquina passa a rotear para lá como se estivesse numa VPN.

Por ser **roteamento** e não SOCKS, você não precisa de proxychains, e o `nmap` funciona sem as limitações citadas acima. O ICMP também passa, já que o agent responde ao ping no lugar dos hosts. O SYN scan ainda pode dar resultados estranhos, então o `-sT` continua sendo a escolha mais segura.

Fluxo principal (sintaxe da v0.6+):

**1. Na máquina de ataque, suba o proxy:**

```bash
sudo ./proxy -selfcert
```

Por padrão ele escuta em `0.0.0.0:11601`.

**2. No pivô, rode o agent:**

```bash
# Linux
./agent -connect 10.50.0.5:11601 -ignore-cert
```

```cmd
:: Windows
agent.exe -connect 10.50.0.5:11601 -ignore-cert
```

**3. No console do proxy (na sua máquina de ataque), configure o túnel:**

```
ligolo-ng » session                                          # escolhe o agent conectado
[Agent : user@pivo] » ifconfig                               # mostra as redes que o pivô enxerga
[Agent : user@pivo] » interface_create --name ligolo
[Agent : user@pivo] » route_add --name ligolo --route 10.200.0.0/24
[Agent : user@pivo] » tunnel_start --tun ligolo
```

> 💡 Em versões antigas (antes da v0.6), a interface e a rota eram criadas manualmente no Linux, e o túnel era iniciado com `start`:
> ```bash
> sudo ip tuntap add user kali mode tun ligolo
> sudo ip link set ligolo up
> sudo ip route add 10.200.0.0/24 dev ligolo
> ```

**4. Agora é só usar normalmente, sem proxychains:**

```bash
nmap -sT -Pn -sV 10.200.0.10
evil-winrm -i 10.200.0.10 -u admin -p 'senha'
```

### Dicas extras do ligolo-ng

**Acessar serviços no localhost do próprio pivô.** O ligolo-ng reserva o IP especial `240.0.0.1`, que aponta para o `127.0.0.1` do agent:

```
[Agent : user@pivo] » route_add --name ligolo --route 240.0.0.1/32
```

Agora `nmap 240.0.0.1` escaneia os serviços que só escutam em localhost no pivô.

**Receber reverse shells e servir arquivos para a rede interna.** Os hosts internos não alcançam você, mas alcançam o pivô. O `listener_add` abre uma porta **no pivô** que encaminha para a sua máquina:

```
[Agent : user@pivo] » listener_add --addr 0.0.0.0:4444 --to 127.0.0.1:4444 --tcp
```

Um host interno que se conecte a `10.200.0.5:4444` cai no seu `nc -lvnp 4444`. O mesmo vale para um `python3 -m http.server` na sua máquina, quando você precisa transferir arquivos.

**Pivô duplo.** Crie um listener no primeiro pivô que encaminhe para a porta 11601 do proxy:

```
[Agent : user@pivo] » listener_add --addr 0.0.0.0:11601 --to 127.0.0.1:11601 --tcp
```

Rode o agent no segundo pivô apontando para o primeiro (`-connect 10.200.0.5:11601`). Ele aparece como uma nova `session`, com a sua própria interface e rotas.

## Alternativas ao ligolo-ng

O ligolo-ng facilita muito, mas em ambientes reais (e em algumas CTFs) você vai encontrar situações em que não consegue (ou não deve) subir binários, por exemplo com um antivírus barrando. Às vezes o pivô nem tem SSH. Por isso, é importante saber fazer tudo de forma mais crua. Algumas alternativas, da que exige menos do pivô para a que exige mais:

### Chisel (SOCKS reverso sobre HTTP)

```bash
# Atacante
./chisel server -p 8080 --reverse

# Pivô
./chisel client 10.50.0.5:8080 R:socks
```

Isso abre um SOCKS5 em `127.0.0.1:1080` no atacante, pronto para o proxychains.

### socat / ncat (relay de porta no pivô)

```bash
# socat: o que chegar na 8000 do pivô vai para 10.200.0.10:80
socat TCP-LISTEN:8000,fork,reuseaddr TCP:10.200.0.10:80

# ncat: mesma ideia
ncat -l -k -p 8000 --sh-exec "ncat 10.200.0.10 80"
```

No atacante: `http://10.50.0.20:8000` → `10.200.0.10:80`.

### Windows nativo: netsh portproxy

Não precisa subir nenhum binário, mas exige privilégio de administrador:

```cmd
netsh interface portproxy add v4tov4 listenaddress=0.0.0.0 listenport=8000 connectaddress=10.200.0.10 connectport=80
netsh interface portproxy show all
```

Lembre-se de liberar a porta no firewall do Windows, se necessário, e de **remover a regra no final** (`netsh interface portproxy delete v4tov4 listenaddress=0.0.0.0 listenport=8000`).

### Windows sem cliente SSH: plink.exe

É o equivalente ao `ssh -R` no Windows:

```cmd
plink.exe -ssh -i chave.ppk -R 8000:10.200.0.10:80 kali@10.50.0.5 -N
```

### sshuttle ("VPN" sobre SSH)

Se o pivô tiver SSH e Python, o `sshuttle` dá uma experiência parecida com a do ligolo-ng, sem subir nenhum binário:

```bash
sshuttle -r user@10.50.0.20 10.200.0.0/24
```

## Conclusão

Aqui vai um pequeno cheatsheet de quando usar cada técnica dependendo da situação:

| Situação | Técnica |
|---|---|
| Preciso de **um serviço específico** na rede interna | `ssh -L`, socat, netsh portproxy |
| Preciso da **rede inteira** e posso usar SSH | `ssh -D` + proxychains, ou sshuttle |
| O pivô **não aceita conexões de entrada** | `ssh -R`, Chisel reverso, agent do ligolo-ng |
| Posso subir binários e quero conforto | ligolo-ng |
| Não posso subir nada (AV, política) | SSH puro, netsh, socat (se já existir) |

O ligolo-ng é a opção mais confortável, mas entender o SSH e o proxychains é o que te salva quando o ambiente não colabora e, é claro, te torna um profissional mais maduro.

> Todas as técnicas deste artigo devem ser usadas apenas em ambientes em que você tem **autorização explícita**: labs, CTFs e pentests com escopo definido.

## Referências

- [ligolo-ng (GitHub)](https://github.com/nicocha30/ligolo-ng)
- [Chisel (GitHub)](https://github.com/jpillora/chisel)
- [proxychains-ng (GitHub)](https://github.com/rofl0r/proxychains-ng)
- [sshuttle (GitHub)](https://github.com/sshuttle/sshuttle)
- `man ssh` e `man sshd` (seções sobre `-L`, `-R`, `-D`, `-J`)
