# ADR-028: Temporada como Raiz do Domínio (Registro por Temporada e Auto-preenchimento)

- **Status:** Proposto
- **Data:** 2026-12-13
- **Relacionado a:** [ADR-025](ADR-025-season-lifecycle-and-rollover.md), [ADR-006](ADR-006-team-roster-season-refactor.md), [ADR-002](ADR-002-postgres-firestore-cqs.md)

## Contexto

Regra de ouro do produto:

> Todo início de temporada começa zerado: tudo será recadastrado, das organizações ao menor
> nível. Nos cadastros deve existir a possibilidade de auto-preenchimento com dados de
> temporadas anteriores. Todas as informações devem estar relacionadas na raiz pela temporada.

Hoje a temporada existe apenas em alguns agregados operacionais (`competitions`,
`pre_registrations`, `pre_registration_windows` — anteriormente filiações, ver [ADR-029](ADR-029-pre-inscricao-interesse-substitui-filiacao.md) — e `rosters`). Organizações, agremiações, times,
pessoas, sedes e usuários são globais, e nada garante que uma consulta esteja no contexto da
temporada.

## Decisão

1. **Modelo:** identidade única + registro por temporada (Modelo B). Identidades persistem com
   chaves naturais únicas (CPF, CNPJ, e-mail); cada temporada possui seus próprios registros.
2. **Início de temporada:** a temporada nova começa **vazia**. Nada é copiado automaticamente e
   o histórico da anterior é preservado (somente leitura após `CLOSED`).
3. **Auto-preenchimento:** opcional e explícito, copiando **apenas dados cadastrais** da
   temporada escolhida pelo usuário (nome, sigla, contatos, cores, escudo, sede, documentos).
   Vínculos, elencos, janelas e configurações de competição **não** são copiados.
4. **Raiz:** todo agregado operacional tem `season` direta ou herdada por uma raiz com temporada:
   - `competitions`, `pre_registration_windows`, `pre_registrations`, `rosters` (já têm);
   - `organization_seasons`, `institution_seasons`, `team_seasons` (novas);
   - derivados herdam da raiz: `roster_entries` ← `rosters`; `rounds`, `games`, `standings`,
     `playoffs` ← `competitions`; `plays`, `check-ins` ← `games`.
5. **Separação de campos:**
   - **Identidade** (sem temporada): chaves legais e de login — `organizations.cnpj`,
     `institutions.cnpj`, `persons.cpf`, `users.email`, `venues` (endereço físico).
   - **Registro da temporada**: dados cadastrais mutáveis e operacionais — nome fantasia,
     sigla, contatos, cores, escudo, sede utilizada, status na temporada, diretoria.
6. **Autorização/escopo:** o vínculo do usuário a organização/agremiação é resolvido na
   temporada selecionada. Sem registro na temporada, o acesso é de leitura (ou onboarding).
7. **Consultas:** nenhuma listagem operacional pode rodar sem escopo de temporada; exceções são
   apenas as identidades.
8. **Encerramento:** fechar a temporada continua concluindo pendências (ADR-025) e inicia a
   próxima vazia.

## Consequências

- **Positivas:** isolamento real por temporada, histórico íntegro, sem duplicar CPF/CNPJ,
  login e vínculos estáveis, base para “importar da temporada anterior”.
- **Atenção:** exige backfill das temporadas existentes, resolução de escopo por temporada no
  auth e revisão de todas as queries/listagens dos frontends.

## Plano de implementação

| Fase | Escopo |
|---|---|
| F1 | Migrations Liquibase: `organization_seasons`, `institution_seasons`, `team_seasons` + backfill das temporadas existentes + índices/unicidade (`(organization_id, season)` etc.) |
| F2 | Backend: entidades, repositórios, endpoints de registro por temporada e serviço de “importar dados cadastrais da temporada anterior” |
| F3 | Backend/auth: resolver escopo e claims pela temporada selecionada; listagens exigem temporada |
| F4 | Frontends (Console/Portal): cadastros por temporada com auto-preenchimento; listas filtradas |
| F5 | Virada: validação em staging, congelamento, deploy e abertura da temporada vazia |

## Decisões pendentes

- Times são identidade ou registro por temporada? (proposta: registro, pois entram e saem por temporada)
- Sedes e pessoas precisam de registro por temporada? (proposta: não; pertencem às identidades, e o vínculo ocorre via elenco/competição)
- Usuários com múltiplos vínculos (organização e agremiação) na mesma temporada.
