# Plano — Pré-inscrição de Interesse por Temporada (Substituição de Filiações)

> **Status:** concluído.
> **Decisão arquitetural:** [ADR-029](../../adr/ADR-029-pre-inscricao-interesse-substitui-filiacao.md).

---

## 1. Objetivo

Substituir o módulo de filiações (`affiliation`) e o vínculo estrutural direto Organização ↔ Agremiação (`organizationIds`) por um fluxo leve de **Pré-inscrição de Interesse por Temporada** (`preregistration`), onde agremiações declaram interesse por **Modalidade × Gênero** (`FLAG_5X5`, `FLAG_8X8`, `FLAG_9X9`, `FULL_PADS_11X11` × `MALE`, `FEMALE`) sem aprovação/rejeição e totalmente desacoplado da inscrição formal em competições.

---

## 2. Fases e Checklist

| Fase | Repositório | Escopo | Status |
|---|---|---|---|
| F1 | `flag_platform_docs` | Criar `ADR-029` e este plano | Concluído |
| F2 | `flag_backend` | Liquibase `029` (cria novas tabelas, converte dados 2026, remove antigas), módulo `preregistration`, remoção de `affiliation` e `organizationIds`, ajuste de escopo `ORGANIZATION` e `SeasonService` | Concluído |
| F3 | `flag_portal_bff` | Atualizar `PortalRoutePolicy` para `/api/v1/pre-registration-windows/**` | Concluído |
| F4 | `flag_console_web` e `flag_portal_web` | Remover filiações e `organizationIds`, implementar pré-inscrições (janelas, resumo de demanda, lista de interesse com Modalidade × Gênero) e garantir `flutter analyze` limpo | Concluído |
| F5 | `flag_platform_docs` | Marcar `fluxo_filiacao_e_inscricao_agremiacoes.md` como obsoleto e atualizar referências arquiteturais | Concluído |

---

## 3. Contratos REST (`flag_backend`)

- `POST /api/v1/organizations/{organizationId}/pre-registration-windows` — abrir/atualizar janela
- `POST /api/v1/organizations/{organizationId}/pre-registration-windows/{season}/close` — encerrar janela
- `GET /api/v1/organizations/{organizationId}/pre-registration-windows` — listar janelas da organização
- `GET /api/v1/pre-registration-windows/open` — listar janelas abertas
- `POST /api/v1/institutions/{institutionId}/pre-registrations` — registrar/atualizar interesse (`organizationId`, `season`, `items: [{modality, gender}]`, `notes`)
- `DELETE /api/v1/institutions/{institutionId}/pre-registrations/{preRegistrationId}` — retirar interesse
- `GET /api/v1/institutions/{institutionId}/pre-registrations` — listar pré-inscrições da agremiação
- `GET /api/v1/organizations/{organizationId}/pre-registrations` — listar interessadas (paginado; `q`, `season`, `modality`, `gender`)
- `GET /api/v1/organizations/{organizationId}/pre-registrations/summary` — resumo consolidado por `modality × gender` (`season`)
- `POST /api/v1/organizations/{organizationId}/pre-registration-windows/{season}/regenerate-token` — regenerar token do link público
- `GET /api/v1/public/pre-registrations/{token}` — consultar janela pública + identidade visual da organização (sem login)
- `POST /api/v1/public/pre-registrations/{token}` — enviar pré-inscrição aberta via link público (sem login)

---

## 4. Fora de Escopo

- `flag_admin_web` (legado, ADR-026).
- Inscrição formal de equipes em competições (`competition_enrollment_windows`, `competition_teams`) — permanece separada e inalterada.
- `flag_public_app` e `flag_referee_app` — não consomem filiação.
