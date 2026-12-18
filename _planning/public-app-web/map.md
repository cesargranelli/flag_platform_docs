# Public App na Web (Firebase Hosting)

> **Status:** em execução (P1, P3 e P4 concluídos localmente; P2 aguarda validação no Hub)
> **Prefixo:** `PUBWEB`
> **Decisões do responsável (sessão de 2026-12-17):**
> - Alvo: **Flutter Web** do `flag_public_app` publicado no **Firebase Hosting**.
> - Domínio: **novo site `flagplay`** no projeto Firebase `flag-platform` → `https://flagplay.web.app`.
> - Pipeline: **no Hub de infraestrutura** (`flag_platform_infra`), seguindo o padrão Hub-Satélite.

## Objetivo

Disponibilizar a versão web do app público (torcedor/atleta) em `https://flagplay.web.app`,
construída a partir do mesmo código do app Android, com publicação automatizada pelo Hub.

## Fases

| Fase | Escopo | Status |
|---|---|---|
| P1 | Configuração do Firebase Hosting no `flag_public_app` | [PUBWEB-01](issues/PUBWEB-01-hosting-firebase.md) — concluído |
| P2 | Pipeline de build/deploy web no Hub + dispatch do satélite | [PUBWEB-02](issues/PUBWEB-02-pipeline-hub.md) — implementado, aguardando execução |
| P3 | CORS do backend para a origem `https://flagplay.web.app` | [PUBWEB-03](issues/PUBWEB-03-cors-backend.md) — concluído |
| P4 | Ajustes web do app (manifest/identidade) e validação | [PUBWEB-04](issues/PUBWEB-04-app-ajustes-web.md) — concluído |

## Repositórios afetados

- `flag_public_app` — configuração de hosting e dispatch de deploy.
- `flag_platform_infra` — job de build web + deploy no Firebase Hosting.
- `flag_backend` — origem CORS adicional.
- `flag_platform_docs` — este tracker.

## Fora do escopo

- Domínio próprio (`flagplay.com.br` etc.) no Hosting — pode ser vinculado depois no Console.
- Substituir o deploy Android já existente na Google Play.
- Migrar os demais frontends (`console_web`, `portal_web`) do Cloudflare Pages.
