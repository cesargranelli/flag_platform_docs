# ADR-029: Pré-inscrição de Interesse por Temporada Substitui Filiação de Agremiações

- **Status:** Aprovado
- **Data:** 2026-12-14
- **Relacionado a:** [ADR-025](ADR-025-season-lifecycle-and-rollover.md), [ADR-026](ADR-026-separacao-plataformas-web-bff-design-system.md), [ADR-028](ADR-028-temporada-como-raiz-do-dominio.md)

## Contexto

O modelo anterior vinculava agremiações diretamente a organizações por meio de **filiações** (`institution_affiliations`, `affiliation_windows` e `organizationIds` no cadastro de agremiações), exigindo fluxo de aprovação/recusa no nível da organização.

Na operação real do flag football:

1. Organizações (federações/ligas) **não possuem** agremiações associadas diretamente; o vínculo esportivo formal pertence às **competições** criadas pela organização.
2. Antes da montagem das competições, as agremiações demonstram interesse em participar da temporada de uma ou mais organizações — como **pré-inscrição** — indicando **modalidade** (`5x5`, `8x8`, `9x9`, `11x11`) e **gênero** (`M` ou `F`).
3. Essa pré-inscrição é **somente uma lista de interesse** (sem aprovação/recusa) que fornece insumo para a organização planejar formatos, grupos e calendário.
4. A inscrição formal de equipes ocorre posteriormente na competição (`competition_enrollment_windows` e `competition_teams`), de forma **totalmente separada**.

## Decisão

1. **Remover o conceito de filiação** e o vínculo direto Organização ↔ Agremiação:
   - Remoção do módulo `affiliation`, do enum `AffiliationStatus`, de `InstitutionOrganizationRepository`, de `organizationIds` nos DTOs/cadastros de agremiação, do endpoint `PUT /api/v1/institutions/{id}/organizations` e de `POST /api/v1/organizations/{organizationId}/teams`.
2. **Introduzir Pré-inscrição de Interesse por Temporada (`preregistration`):**
   - `pre_registration_windows`: período aberto pela organização por temporada (`organization_id`, `season`, `title`, `start_date`, `end_date`, `status`, `instructions`).
   - `pre_registrations`: registro de interesse de uma agremiação em uma organização na temporada (`institution_id`, `organization_id`, `season`, `notes`, `registered_at`, `registered_by`). Uma agremiação pode se pré-inscrever em múltiplas organizações na mesma temporada.
   - `pre_registration_items`: pares `(modality, gender)` declarados pela agremiação (`FLAG_5X5`, `FLAG_8X8`, `FLAG_9X9`, `FULL_PADS_11X11` × `MALE`, `FEMALE`).
   - Sem aprovação/rejeição: a agremiação cria/atualiza ou retira seu interesse enquanto a janela estiver aberta.
3. **Separação total da inscrição em competições:**
   - Pré-inscrições não criam inscrições automáticas em competições. A inscrição formal continua em `competition_enrollment_windows` e `competition_teams`.
4. **Visibilidade do escopo `ORGANIZATION`:**
   - Sem filiação permanente, usuários com escopo `ORGANIZATION` visualizam agremiações (e respectivos times) que tenham **pré-inscrição registrada** na sua organização **ou** times inscritos em competições da sua organização.
5. **Migração dos dados existentes (2026):**
   - Changeset Liquibase `029-pre-registrations-replace-affiliations.yaml` (PostgreSQL e Oracle) copia `affiliation_windows` → `pre_registration_windows` e converte `institution_affiliations` (exceto `REJECTED` e `CANCELLED`) → `pre_registrations` (sem itens em `pre_registration_items`, preservando o histórico), removendo em seguida `institution_affiliations` e `affiliation_windows`.
6. **Link público compartilhável e personalização do Portal (Migration `030`):**
   - `pre_registration_windows.public_token`: token único e regenerável por janela, permitindo acesso público sem login em `/pre-inscricao/:token` (`GET` e `POST /api/v1/public/pre-registrations/{token}`).
   - `pre_registrations.institution_id` é opcional para envios via link aberto, armazenando `institution_name`, `institution_type`, `contact_name`, `contact_email` e `contact_phone`.
   - No `flag_portal_web`, a Home do organizador substitui o card "Minha Organização" pelo card **"Pré-inscrições"**, o header e a Home adotam identidade visual da organização (escudo, nome e cor primária com contraste automático), o menu do usuário oferece acesso direto a **Dados da Organização**, e organizadores aprovados sem organização são redirecionados automaticamente para `/organizations/new` no primeiro login.
7. **Escopo de frontends:**
   - Aplicado a `flag_portal_web`, `flag_console_web` e `flag_portal_bff`. `flag_admin_web` é legado (ADR-026) e fica fora da mudança.

## Consequências

- **Positivas:** alinhamento fiel ao domínio real, eliminação de fluxo artificial de aprovação de filiação, insumo estruturado de demanda (`modality × gender`) para planejamento de competições, liberdade para agremiações participarem de múltiplas federações/ligas.
- **Atenção:** quebra de contrato nos endpoints `/api/v1/affiliation-windows/**` e `/api/v1/organizations/{id}/affiliations/**` e remoção de `organizationIds` em `/api/v1/institutions`; backend, BFF e frontends devem ser publicados em conjunto.
