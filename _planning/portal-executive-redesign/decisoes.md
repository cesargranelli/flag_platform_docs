# Decisões — Redesign Web Executive (Portal & Console)

> Registro oficial de decisões arquiteturais e de UX/UI para o novo padrão **Web Executive** (Flag Play Console e Flag Play Portal), conforme governança de documentação (`flag_platform_docs`).

---

## 1. Substituição do Design Kickster nos Frontends Web
- **Decisão:** Os frontends Web (`flag_console_web` e `flag_portal_web`) estão **substituindo definitivamente o design Kickster** pelo novo **Design System Web Executive** (`package:flag_design_system/web.dart`), separado do entrypoint Mobile (`package:flag_design_system/mobile.dart`).
- **Diretriz operacional:**
  - Todo componente novo ou refatorado para Web (ex.: barra de contexto de entidade, menu de acesso rápido, drawers, tabelas, formulários) deve ser construído no padrão **Web Executive** em `flag_design_system/lib/web.dart` (consumido por Console e Portal da mesma forma), aposentando gradualmente padrões visuais, tokens legados (como `#FD6B22`, sombras, gradientes) e referências ao Kickster nos frontends Web.
  - O Mobile (`flag_public_app`, `flag_referee_app`) permanece desacoplado em `mobile.dart`.

## 2. Navegação em Telas Profundas (Substituição do Breadcrumb — Estilo C Aprovado)
- **Contexto:** Telas com múltiplos níveis hierárquicos (`Agremiações → Clube → Equipes → Elenco → Importar`; `Competições → Competição → Equipes / Jogos / Chaveamento / Configurações`) sofrem com *pogo-sticking* quando dependem apenas de breadcrumbs lineares.
- **Decisão aprovada (Estilo C — Barra Compacta com Pílulas Segmentadas + Switcher):**
  - Na topbar (`60px`), o breadcrumb é substituído por `ExecutiveEntityTopContext` (`← Módulo | [Escudo/Ícone] Nome da Entidade ▾` com seletor rápido de troca direta + status + metadados).
  - No topo do workspace, `ExecutiveWorkspaceToolbar` exibe pílulas segmentadas (`ExecutiveSegmentedNav`) à esquerda + ações contextuais (CTAs) à direita.
- **Implementação:**
  - Componentes criados no Design System Web Executive: `flag_design_system/lib/src/web/executive_entity_context_bar.dart` (exportado em `flag_design_system/lib/web.dart`).
  - Aplicado inicialmente em **Agremiações** (`institution_detail_screen`, `institution_edit_screen`) e **Competições** (`competition_detail_screen`, `competition_teams_screen`, `competition_games_screen`, `competition_playoff_bracket_screen`).
