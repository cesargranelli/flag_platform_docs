# ADR-027: Renomeação de Marca "Flag Football Brasil" → "Flag Play Brasil"

- **Status:** Proposto (decisões do P0 tomadas; aguardando aprovação final do cronograma)
- **Data:** 2026-12-12
- **Relacionado a:** [ADR-026](ADR-026-separacao-plataformas-web-bff-design-system.md), [ADR-025](ADR-025-season-lifecycle-and-rollover.md)

## Contexto

O nome "Flag Football Brasil" passou a ter impedimento legal. Todo o ecossistema (14 repositórios)
deve migrar para a marca **"Flag Play Brasil"**, inclusive as fichas da Google Play Store. O nome
do esporte ("Flag Football") não é uma marca e permanece inalterado.

Levantamento de ocorrências da marca antiga (busca exata, case-insensitive): 11 resultados, sendo
9 de marca a substituir e 2 em dados raspados de terceiros (`flag_platform_agent/data/raw`), que
não são alterados.

## Decisão

### P0.1 — Escopo
Rebrand de **todo o ecossistema** (opção C): app público, app do árbitro, console, portal, fantasy,
backend, BFFs, infraestrutura e documentação.

### P0.2 — Nome e arquitetura de marcas
- Marca completa: **Flag Play Brasil**; marca curta: **Flag Play**.
- Produtos: **Flag Play + sufixo** (Flag Play Árbitros, Flag Play Console, Flag Play Portal,
  Flag Play Fantasy).
- **Flag Platform**: faseado — "Flag Play" no produto, "Flag Platform" no técnico.
- Monograma: **nenhum**; a identidade é o símbolo da bola com fitas.

### P0.3 — Identidade visual
- Apenas texto/wordmark: mantém o símbolo e a paleta; regenerar ícones, splash e feature graphic.
- "FLAG SPORT" na app bar do app público passa a **"FLAG PLAY"**.

### P0.4 — Identificadores técnicos
Mantidos: ApplicationIds (`br.com.flagplatform.flag_public_app`, `br.com.flagplatform`), pacotes,
groupId, projeto Firebase `flag-platform`, domínios `america.app.br`, repositórios GitHub, imagens
de container, schema `platform` e o design system Kickster.

### P0.5 — Google Play Store
Troca imediata (antes do início da próxima temporada): título, ícone 512, feature graphic,
screenshots e descrições das fichas do app público e do app do árbitro.

### P0.6 — Jurídico e comunicação
- **Troca seca**, sem menção ao nome antigo.
- Validação jurídica **dispensada** (nome já validado pelo responsável).
- Disponibilidade indicativa: `flagplay.com.br`, `flagplaybrasil.com.br`, `flagplay.app.br` e
  `flagplaybrasil.com` sem registro DNS; `flagplay.com` registrado (à venda). Nenhum domínio novo
  será adicionado (P0.4).

## Consequências

- **Positivas**: marca legalmente segura, sem quebra de instalações/avaliações (package IDs
  mantidos) e sem migração de dados.
- **Atenção**: a ficha da Play Store depende de revisão do Google; o CI dos frontends
  (Console/Portal) precisa do checkout do `flag_design_system` para publicar.

## Plano de execução

| Fase | Escopo | Dependências |
|---|---|---|
| P1 | 9 pontos de marca + placeholders web + FLAG SPORT + Sobre do árbitro | — |
| P2 | Ajustar `generate_flat_brand_assets.ps1` e regerar assets | P1 |
| P3 | Ficha da Play Store (título e assets) | P2 + release do app público |
| P4 | READMEs, apresentações e materiais | P1 |

## Critérios de aceite

- Zero ocorrências da marca antiga em arquivos de marca (excluindo dados de terceiros e o esporte).
- Assets regerados e conferidos (ícone, splash, feature graphic).
- Launcher, Sobre, título e web manifest exibindo "Flag Play …".
- Ficha da Play Store atualizada.
- Este ADR aceito e registrado no tracker de `_planning`.
