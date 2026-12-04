---
title: "Como é trabalhar no SOC"
date: 2026-12-01
description: "Aqui eu conto como é o dia a dia de alguém que trampa no SOC"
tags: ["SOC", "WAF", "logs", "SIEM"]
---

## Ferramentas

| Ferramenta | Uso |
|---|---|
| `SIEM` | Plataforma que coleta, normaliza e correlaciona logs de várias fontes (firewall, endpoint, servidores) para detectar ameaças e gerar alertas. Exemplos: Splunk, Wazuh, Sentinel. |
| `WAF` | Firewall de aplicação web: filtra e bloqueia tráfego HTTP/HTTPS malicioso (SQLi, XSS etc.) antes de chegar à aplicação. |
| `CVE` | Identificador padronizado e público de vulnerabilidades conhecidas, no formato CVE-ANO-NÚMERO, mantido pela MITRE. |
| `AbuseIPDB` | Base colaborativa de reputação de IPs, onde usuários reportam atividade maliciosa. Serve para consultar se um IP é suspeito durante a triagem. |

## Introdução

Bom, atualmente estou com cerca de 6 meses de experiência na área de Blue Team, mais especificamente no SOC (Security Operations Center), e gostaria de contar como está sendo minha experiência e o que esperar de uma vaga brasileira, para quem tem curiosidade.

## Afazeres

Primeiramente, é importante entender o que um analista de SOC júnior (o meu caso) faz. Você será responsável por usar e entender uma ferramenta principal chamada SIEM: ela tem a função de reunir todos os logs (eventos) dos endpoints que tenham um agente SIEM instalado e usar isso como contexto de monitoramento. É importante avisar que, normalmente, você como juninho não vai entrar num SIEM, como por exemplo o Wazuh, e buscar os logs crus por lá. Você terá uma plataforma de casos à sua disposição. E aí você me pergunta: por quê? Bem, porque o SIEM pega literalmente TODOS os logs (eventos) que acontecem nas máquinas e junta tudo na plataforma. Seria humanamente impossível analisar tudo, pelo altíssimo ruído informacional, já que isso daria centenas de milhares de logs.

Com isso dito, nessa plataforma de casos você verá os logs mais relevantes disponíveis. Normalmente são: múltiplas falhas de autenticação, usuários conectando-se à VPN, autenticação em serviços importantes como o Firewall, mudanças em contas no Active Directory, dispositivos externos (impressoras, teclados, pendrives) sendo conectados ao endpoint e, é claro, tentativas de ataque, sejam elas SQL Injection, XSS e afins.

A maioria dos casos vai ser de falsos-positivos (casos legítimos, sem impacto malicioso), mas, na hora de finalizar o caso, você precisará explicar o porquê daquilo. Aí entra a parte analítica. Em casos onde há impacto malicioso, tipo um ataque web que passou com código 200 (bem-sucedido), você precisará abrir um ticket e escalar para o time de N2.

No meu caso, eu sou meio que um Jr. misturado com N2: eu entro no WAF, bloqueio IP malicioso se for preciso e, dependendo do dia, entro no SIEM e atualizo o kernel de alguma máquina Linux que está sendo afetada por uma CVE (vulnerabilidade já registrada em um banco de dados público). Mas eu faço essas funções porque quero aprender o máximo possível; sendo um juninho, isso não está no seu escopo de funções.

## Cotidiano

O cotidiano é bem tranquilo. Eu comparo o trabalho de SOC com o de um "porteiro digital", pois vários casos chegam na sua mesa e você precisa decidir se é um tráfego legítimo e se vai deixar passar ou não. E só pra deixar claro: isso não é, de forma nenhuma, desmerecer a função. É só uma analogia que eu criei para explicar, para as pessoas que não são da área, o que eu faço exatamente. Nunca fui muito de perfumar e colorir o que eu faço para as outras pessoas, então é esse o termo que eu uso normalmente 🤖.

Você normalmente trabalhará na escala 12x36 (um dia sim, outro não). Normalmente é home-office ou híbrido (meu caso), já que não faz muito sentido ir à empresa integralmente para ficar olhando para a tela do PC, analisando e triando casos, sendo que dá para fazer tudo isso em casa.

É uma rotina boa, depois que você acostuma. Você trampa a maioria do dia (ou da noite) e sai bem cansado, não vou mentir, mas, para compensar, o seu outro dia é livre, então dá para usar para tudo o que você quiser fazer. No meu caso, eu fico das 07:00 às 19:00. Contando no papel, você trabalha uma quantidade menor de horas mensais do que alguém que trampa na escala 5x2.

## Como entrar na área:

O trabalho de SOC normalmente é a primeira vaga que você terá em segurança (a não ser que você seja um fodão que já tem alguma certificação reconhecida, CVEs descobertas ou vários bugs validados em Bug Bounty). Se não é o caso, você precisará de experiência e, normalmente, para isso você precisará de um histórico em TI. Quem está no SOC costuma já ter experiência em Suporte, Redes ou Infra. Além disso, projetos no GitHub, uma certificação, um LinkedIn ativo (🫩) e, é claro, ter contatos na área são facilitadores absurdos para a entrada.

### Boa sorte!

Bom, se você leu até aqui, quer dizer que você tem genuíno interesse na área, e eu só posso desejar boa sorte. A área de cibersegurança vai crescer bastante nos próximos anos e, se compararmos com uma corrida, o Brasil ainda está engatinhando em comparação a outros países. Mas, se tiver uma visão otimista desse fato, isso quer dizer que dá mais tempo para se preparar para as próximas oportunidades e também, é claro, que a régua aqui é baixa (infelizmente). Isso quer dizer que, se fizer o básico bem feito, você pode sim ter chances realistas de entrar na área, mesmo sem Q.I. (Quem Indica), que foi o meu caso.

Ademais, bons estudos e priorize sempre a constância: nunca falte, faça o seu melhor todos os dias e você quase que inevitavelmente terá sucesso.
