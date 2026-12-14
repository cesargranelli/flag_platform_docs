# Fluxo Lógico da Plataforma — Organizações: Cadastro e Relacionamentos

> **Status:** Vigente
> **Data:** 14 de Dezembro de 2026
> **Diagrama interativo:** [fluxo-organizacoes.html](fluxo-organizacoes.html)
> **Fonte da verdade técnica:** `flag_backend` (módulos `organization`, `affiliation`, `season`, `user`, `institution`), `flag_console_web` e `flag_portal_web`

---

## 1. Objetivo

Mapear **como a plataforma funciona do ponto de vista das organizações** — o cadastro e
os relacionamentos que uma organização constrói ao longo da temporada. É o segundo par
documental no padrão `.md` + `.html` interativo (ver
[governanca-documentacao.md](governanca-documentacao.md)) e o primeiro recorte do
mapeamento de fluxo lógico da plataforma.

O **ponto inicial central** é a Organização (`organizations`); cada trilha do diagrama é
um caminho que sai dela.

---

## 2. Atores e escopos

| Papel | Escopo típico | Onde opera |
| :--- | :--- | :--- |
| `ADMIN` | `PLATFORM` | Console (`console.flagplay.com.br`) |
| `ORGANIZER` | `ORGANIZATION` | Portal (`portal.flagplay.com.br`) |
| `MANAGER` | `INSTITUTION` | Portal |
| `COMMISSIONER` / `REFEREE` | `INSTITUTION` | Operação de jogo |
| `FAN` | sem vínculo | App público |

O **escopo é sempre derivado no servidor** (`AccessScope.resolve`):

```
ADMIN                      → PLATFORM
organizationId preenchido  → ORGANIZATION
institutionId preenchido   → INSTITUTION
sem vínculo                → PENDING_LINK
```

O cliente nunca envia o escopo: ele vem do token (ESC-01/ESC-02).

---

## 3. As trilhas do fluxo

### 3.1 Cadastro da organização

1. **Acesso:** usuário `ACTIVE` com papel `ADMIN` ou `ORGANIZER`.
2. **Identidade:** tipo (`FEDERAÇÃO`, `ASSOCIAÇÃO` ou `LIGA`), nome fantasia, razão
   social, sigla, ano de fundação, documento (CNPJ/CPF), presidente (nome e CPF),
   contatos, endereço, cores e logo.
3. **Validações:** nome fantasia único; documento válido e único quando informado; CPF
   do presidente obrigatório e válido (o mesmo presidente pode presidir várias
   organizações).
4. **Onboarding:** se o organizador logado ainda não tem organização vinculada, é
   vinculado automaticamente à recém-criada; a organização nasce `ACTIVE`.
5. **Edição:** `PUT` parcial, mesmas validações de unicidade.

### 3.2 Hierarquia entre organizações

- `organizations.parent_id` referencia a própria tabela.
- **Pai:** `FEDERAÇÃO`, `LIGA` ou `ASSOCIAÇÃO`.
- **Filha:** `LIGA` ou `ASSOCIAÇÃO`.
- Uma organização não pode ser associada a si mesma; cada filha tem no máximo um pai.
- A associação pode ser removida (`parent_id` volta a `null`).
- Endpoints `/organizations/{id}/clubs` (deprecados desde 1.15.0).

### 3.3 Usuários e acesso

- `users.organization_id` ou `users.institution_id` definem o dono do usuário.
- Papéis: `ADMIN`, `ORGANIZER`, `COMMISSIONER`, `REFEREE`, `MANAGER`, `FAN`.
- Usuários pendentes são aprovados/rejeitados no Console.
- Visibilidade: `ORGANIZATION` lista apenas a própria organização; `INSTITUTION`
  recebe 403 na listagem de organizações; anônimo vê as ativas; `ADMIN` pode incluir
  desativadas.

### 3.4 Filiação de agremiações (por temporada)

```
Organização abre janela  →  Agremiação solicita  →  Organização revisa  →  vínculo na temporada
   affiliation_windows       institution_affiliations   approve / reject      institution_affiliations
```

- A **janela** é por organização e temporada; só aceita pedidos enquanto `OPEN` e
  dentro do período.
- O pedido nasce `PENDING`; `APPROVED`/`PENDING` existentes bloqueiam novo pedido;
  `REJECTED`/`CANCELLED` reabrem o mesmo registro como `PENDING`.
- A revisão grava revisor, data e (na rejeição) motivo.
- A filiação aprovada é a **fonte única** da relação agremiação ↔ organização na
  temporada.
- A janela pode ser fechada a qualquer momento.

### 3.5 Temporada e registros cadastrais

- Ciclo: `UPCOMING → ACTIVE` (única) `→ CLOSED`; encerrada é histórico somente leitura.
- Contexto por requisição pelo header `X-Season-Code`.
- `organization_seasons`, `institution_seasons` e `team_seasons` guardam o snapshot
  cadastral da temporada.
- **Auto-preenchimento:** com `sourceSeason` copia de outra temporada; sem ele copia da
  identidade atual. Idempotente se o registro já existe.
- **Importação em lote** (`ADMIN`): só dados cadastrais — não copia vínculos, elencos,
  janelas nem competições.
- `/season-registrations/me` informa o escopo do usuário na temporada.

### 3.6 Operação esportiva

- `competitions.organization_id`: o campeonato pertence à organização.
- `competition_teams`: equipes inscritas, com grupo, conferência/divisão e seed.
- Rodadas → jogos → lances; classificação e playoffs derivados.
- `venues` pertencem à organização (ou agremiação) e sediam jogos.

### 3.7 Ciclo de vida

- **Desativar:** exclusão lógica (`INACTIVE`), `ADMIN` ou `ORGANIZER`.
- Desativada some das listagens; detalhe só para `ADMIN`.
- **Reativar:** exclusivo do `ADMIN`.

---

## 4. Modelo de relacionamentos (visão escrita)

```
                        ┌─────────────────────────────┐
                        │        ORGANIZAÇÃO         │
                        │        organizations        │
                        └──┬────┬────┬────┬────┬─────┘
        ┌─────────────────┘    │    │    │    └──────────────────┐
        ▼                      ▼    │    ▼                       ▼
 parent_id (hierarquia)   usuários  │  janelas de filiação   campeonatos
   federação/liga/assoc.  (escopo)   │  (por temporada)        (competitions)
                                    ▼
                            filiações (institution_affiliations)
                                    │
                                    ▼
                              agremiações ──▶ equipes ──▶ elencos ──▶ atletas
                                    │
                                    ▼
                         registros por temporada (snapshots)
                organization_seasons · institution_seasons · team_seasons
```

---

## 5. Lacunas observadas na revisão

1. `InstitutionOrganizationRepository` fixa a temporada `"2026"` no código, fora do
   modelo de temporada como raiz (ADR-028).
2. Os endpoints de associação de clubes estão deprecados e citam `CLUB/UNIVERSITY`,
   mas `OrganizationType` só tem `FEDERAÇÃO`, `ASSOCIAÇÃO` e `LIGA`.
3. O usuário tem um único vínculo (`organization_id` **ou** `institution_id`): não há
   multi-vínculo por usuário.
4. A solicitação de filiação valida a janela da temporada, mas não o status `ACTIVE`
   da organização.

---

## 6. Como usar o diagrama interativo

1. A **Organização** é o nó central.
2. Clique em uma **trilha** para expandir suas etapas em cadeia.
3. Clique em uma **etapa** para ver regras, resultado e endpoints no painel.
4. Busca filtra trilhas e etapas; arraste o fundo e use a rolagem para navegar.
