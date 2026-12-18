# PUBWEB-03: CORS do backend para https://flagplay.web.app

> **Type:** backend
> **Status:** resolved
> **Effort:** public-app-web
> **Repo(s):** flag_backend, flag_platform_infra

## Contexto

O app web roda no navegador e chama a API REST em `https://api.flagplay.com.br`. O backend
restringe origens via `app.cors.allowed-origins`; a origem do Hosting precisa estar liberada.

## Critérios de aceitação

- [ ] `https://flagplay.web.app` incluída nos defaults de `application.yml`,
      `application-staging.yml` e `application-production.yml`.
- [ ] Default do `CORS_ALLOWED_ORIGINS` no `docker-compose.yml` do Hub atualizado.
- [ ] Verificado que a variável da VM não sobrescreve com uma lista sem a nova origem.
