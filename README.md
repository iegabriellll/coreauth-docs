# CoreAuth Docs

Documentação oficial do CoreAuth, construída com [Mintlify](https://mintlify.com).

## Como subir no Mintlify

1. Crie uma conta em https://mintlify.com
2. Crie um novo repositório no GitHub e faça push desta pasta
3. No painel do Mintlify, conecte o repositório
4. Configure o domínio customizado `docs.coreauth.com.br` apontando o CNAME para o Mintlify

## Estrutura

```
coreauth-docs/
├── mint.json              ← Configuração principal (cores, sidebar, logo)
├── introduction.mdx       ← Página inicial
├── quickstart.mdx         ← Guia de início rápido
├── authentication.mdx     ← Métodos de autenticação
├── logo/
│   └── dark.svg           ← Logo do site
├── favicon.svg
├── guides/
│   ├── licenses.mdx
│   ├── users.mdx
│   ├── tokens.mdx
│   ├── sessions.mdx
│   ├── subscriptions.mdx
│   ├── webhooks.mdx
│   ├── event-logs.mdx
│   └── security.mdx
└── api-reference/
    ├── overview.mdx
    ├── init.mdx
    ├── login.mdx
    ├── register.mdx
    └── license.mdx
```

## Editando conteúdo

Todos os arquivos são `.mdx` (Markdown + JSX). Edite diretamente e o Mintlify atualiza automaticamente ao fazer push.

## Cores (conforme o site principal)

- Background: `#0a0a0a`
- Primary: `#ebebeb`
- Light: `#f5f5f5`
