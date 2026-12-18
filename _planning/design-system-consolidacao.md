# Consolidação do Design System (DS-first)

> Plano de centralização do design system da Flag Platform, substituindo as cópias locais do kit Kickster pelo `flag_design_system`, com camada de compatibilidade que protege o modelo antigo.

| Propriedade | Valor |
|---|---|
| **Status** | Em andamento (fatia 1 concluída) |
| **Data** | 2026-12-17 |
| **Referências** | ADR-026 (separação Web/BFF/Design System), AGENTS.md |
| **Inventário** | [design-system-inventario.md](design-system-inventario.md) |

---

## 1. Contexto

O `flag_design_system` é o DS oficial (ADR-026) com três entrypoints: `web.dart`, `mobile.dart` e `tokens.dart`. Apenas os frontends web (`flag_console_web`, `flag_portal_web`, `flag_admin_web`) o consomem. Os apps mobile (`flag_referee_app`, `flag_public_app`) mantêm cópias locais completas do kit Kickster.

## 2. Diagnóstico

| Repositório | Componentes Kickster locais |
|---|---|
| `flag_design_system` | 24 |
| `flag_referee_app` | 38 |
| `flag_public_app` | 37 |
| `flag_admin_web` / `flag_console_web` / `flag_portal_web` | 5 cada |

- **Sem fonte da verdade única**: componentes de mesmo nome têm hashes diferentes entre DS, Referee e Public (ex.: `kickster_button`, `kickster_input`, `kickster_dropdown`, `kickster_toggle`, `kickster_dialog`). O inventário completo está em [design-system-inventario.md](design-system-inventario.md).
- **Camada de marca fora do DS**: `AppBrandTheme` (superfícies navy/dourado) existe só nos apps mobile e difere entre eles.
- **Tokens mobile fora do DS**: `AppSizes`, `AppSpacing`, `AppRadii`, `AppElevation`, `AppMotion` viviam apenas no `flag_referee_app`.
- **Lacunas de export**: o `mobile.dart` não expunha componentes touch-first que já existiam no DS (`KicksterButton`, `KicksterInput`, `KicksterDropdown`, `KicksterCheckbox`, `KicksterCard`, `KicksterMenuAnchor`, etc.).

## 3. Estratégia: DS-first com camada de compatibilidade (strangler)

Regras:

1. **O DS é a única casa** de componentes e tokens de design. Nenhum componente novo de DS nasce em app.
2. **O modelo antigo é protegido**: os arquivos locais dos apps são mantidos como re-export (`export ... show ...`) do DS, sem quebrar imports. A migração é arquivo a arquivo.
3. **Paridade antes da troca**: como as cópias divergiram, cada componente só é migrado após checklist de paridade (API, tokens, estados, acessibilidade).
4. **Versionamento**: o DS segue SemVer com tag por release; apps apontam para path em dev e para tag em CI/produção.

### Alternativas consideradas

| Opção | Prós | Contras | Decisão |
|---|---|---|---|
| Big bang (substituir tudo de uma vez) | rápido | alto risco de regressão visual | ❌ |
| **Strangler + compat** | sem quebra, incremental, preserva o legado | exige disciplina e período de duas camadas | ✅ |
| Só novos componentes no DS | esforço mínimo | forks continuam divergindo | ❌ |

## 4. Fases

### Fase 1 — Camada de marca no DS ✅ (2026-12-17)
- [x] `src/brand/brand_tokens.dart`: `AppSizes`, `AppSpacing`, `AppRadii`, `AppElevation`, `AppMotion`.
- [x] `src/brand/brand_theme.dart`: `AppBrandTheme` (superfícies, textos e estilos de CTA).
- [x] `mobile.dart` re-exporta a camada de marca e os componentes touch-first já presentes no DS.
- [x] `flutter analyze` do DS sem issues.

### Fase 2 — Compat layer no Referee ✅ (2026-12-17)
- [x] Dependência `flag_design_system` (path) no `flag_referee_app`.
- [x] `app_brand_theme.dart` e `app_sizes.dart` do app viraram re-export do DS.
- [x] `google_fonts` alinhado para `^8.0.0` (constraint do DS).
- [x] `flutter analyze` do Referee sem issues.

### Fase 3 — Paridade componente a componente ⏳
Para cada componente do inventário com cópia local:
- [x] `KicksterDropdown` + `KicksterMenuAnchor` com suporte `onBrand` (DS e Referee), aplicado no header (campeonato/rodada/jogo) e no seletor de perfil do cadastro.
- [ ] Decidir a variante canônica do `KicksterDropdown` (Web Executive 40px × Mobile 52px) antes de unificar as cópias.
- [ ] Diff semântico (API pública, tokens, estados, a11y) entre DS e app.
- [ ] Ajustar o DS para absorver o que o app precisa (sem quebrar consumidores web).
- [ ] Trocar o arquivo local por re-export.
- [ ] Verificar tela afetada.

### Fase 4 — Public App ⏳
- [ ] Repetir Fases 2 e 3 no `flag_public_app`.

### Fase 5 — Limpeza e governança ⏳
- [ ] Migrar `app_colors.dart`/`app_text_styles.dart` locais para `tokens.dart` do DS.
- [ ] Remover re-exports de compatibilidade.
- [ ] CI: bloquear novos arquivos `kickster_*` fora do DS.
- [ ] Atualizar ADR-026 com o estado final.
- [ ] Atualizar o `AGENTS.md` com a regra "DS tem uma única casa".

## 5. Guardrails

- Não duplicar componente entre DS e app.
- Não renomear símbolos exportados do DS sem período de deprecação.
- Toda mudança no DS exige `flutter pub get` + `flutter analyze` no DS e nos consumidores.
- Testes unitários/widget pertencem ao `flag_tester_e2e`.
