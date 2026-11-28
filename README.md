# Blog / portfólio de cibersegurança

Site estático feito com [Hugo](https://gohugo.io), sem tema externo (templates em `layouts/`, CSS em `assets/css/main.css`).

## Rodando localmente

```bash
hugo server -D        # http://localhost:1313 (-D mostra rascunhos)
```

## Criando posts

```bash
hugo new content writeups/htb-nome-da-maquina.md
hugo new content bugbounty/xss-no-programa-x.md
hugo new content estudos/notas-sobre-kerberos.md
hugo new content projetos/minha-ferramenta.md
```

Os posts nascem com `draft: true` — mude para `false` quando quiser publicar.

### Campos extras no front matter

| Seção | Campos |
|---|---|
| writeups | `platform`, `difficulty` (Easy/Medium/Hard/Insane) |
| bugbounty | `program`, `severity` (Critical/High/Medium/Low/Info), `status` |
| projetos | `stack` (lista), `weight` (ordem na home) |

### Shortcodes

```markdown
{{< callout type="warning" title="Atenção" >}}Texto em **markdown**.{{< /callout >}}
{{< flag "HTB{...}" >}}
```

Tipos de callout: `info`, `tip`, `warning`, `danger`.

## Personalizando

Edite `hugo.toml`: nome, tagline, painel de status da sidebar e menu. Links pessoais ficam em `content/contato.md`.

O plano de fundo é `static/images/bg.jpg` — basta substituir o arquivo para trocar.

## Publicando (GitHub Pages)

1. Suba o repositório para o GitHub (branch `main`).
2. Em **Settings → Pages**, escolha **Source: GitHub Actions**.
3. Cada push na `main` gera e publica o site (`.github/workflows/hugo.yml`).
4. Domínio próprio: crie `static/CNAME` com o domínio e ajuste `baseURL`.

> Só publique writeups de máquinas aposentadas/eventos encerrados e reports com disclosure autorizado.
