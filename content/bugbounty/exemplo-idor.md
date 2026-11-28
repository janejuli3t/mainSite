---
title: "IDOR expondo dados de pedidos de outros usuários"
draft: true
date: 2026-11-10
description: "Report de exemplo - Work in progress..."
program: "Programa privado"
severity: "High"
status: "Resolvido"
tags: ["idor", "web", "api"]
---

Este é apenas um Report de exemplo! Não há nada relevante aqui, no entanto serão adicionados futuramente.

Work in progress...

{{< callout type="info" title="Disclosure" >}}
Publicado com autorização do programa. Domínios e identificadores foram anonimizados.
{{< /callout >}}

## Resumo

O endpoint `GET /api/orders/{id}` não validava se o pedido pertencia ao usuário autenticado.

## Impacto

Qualquer usuário autenticado conseguia ler nome, endereço e itens de pedidos de terceiros.

## Passos para reproduzir

1. Autentique-se com a conta A e crie um pedido.
2. Autentique-se com a conta B e requisite o ID do pedido da conta A.

```http
GET /api/orders/10452 HTTP/1.1
Host: app.exemplo.com
Authorization: Bearer <token da conta B>
```

## Linha do tempo

- **2026-10-01** — Report enviado
- **2026-10-03** — Triado
- **2026-10-20** — Corrigido e recompensado
