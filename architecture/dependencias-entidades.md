# Dependências entre Entidades — Organização

> **Status:** Vigente
> **Data:** 14 de Dezembro de 2026
> **Diagrama interativo:** [dependencias-entidades.html](dependencias-entidades.html)
> **Fonte da verdade técnica:** entidades JPA e changesets Liquibase do `flag_backend`

---

## 1. Objetivo

Apresentar a **relação entre as entidades do domínio, indicando as dependências entre
elas**. O modelo começa pela **Organização** e crescerá conforme outras entidades forem
documentadas.

Para cada entidade o modelo responde a três perguntas:

1. **O que representa?**
2. **Depende de alguma outra entidade?** (inclusive da Temporada)
3. **Quais dependências estão diretamente ligadas a ela?**

---

## 2. O que a Organização representa

`organizations` é a unidade de governança da plataforma e o **agregado raiz de
identidade**: federação, associação ou liga. É dela que saem os vínculos de usuários,
filiações, campeonatos e janelas de inscrição.

| Aspecto | Valor |
| :--- | :--- |
| Chave primária | `id` (UUID, herdado de `BaseEntity`) |
| Unicidade de negócio | `uk_organizations_trade_name` (`trade_name`) |
| Hierarquia | `parent_id` → `organizations.id` (índice `idx_organizations_parent_id`) |
| Status | `ACTIVE` / `INACTIVE` (exclusão lógica) |
| Temporada | **não há coluna `season` na identidade** |
| Auditoria | `created_at`, `updated_at`, `created_by`, `updated_by` |

Tipos possíveis: `FEDERATION`, `ASSOCIATION`, `LEAGUE`.

---

## 3. Depende de

```
BaseEntity (herança técnica)
        │
        ▼
   ORGANIZAÇÃO ──────────┐
        ▲                 │
        │ parent_id       │
        └─────────────────┘  (auto-relacionamento opcional)
```

| Dependência | Como | Obrigatória? |
| :--- | :--- | :--- |
| `BaseEntity` | Herança JPA (id + auditoria) | Sim (técnica) |
| `organizations` (pai) | `parent_id` → `organizations.id` | Não |

**A Organização não depende da Temporada na identidade.** Ela atravessa as temporadas;
a temporada entra nos registros que apontam para ela (ver §5).

---

## 4. Dependem dela (direto)

| Entidade dependente | Tabela / coluna | Obrigatória? | Cardinalidade | Observação |
| :--- | :--- | :--- | :--- | :--- |
| Usuário | `users.organization_id` | Não | 1 organização : N usuários | Base do escopo `ORGANIZATION` |
| Organização (temporada) | `organization_seasons.organization_id` + `season` | Sim | 1 : N temporadas | Única por (`organization_id`, `season`) |
| Janela de filiação | `affiliation_windows.organization_id` + `season` | Sim | 1 : N janelas | Uma por temporada |
| Filiação | `institution_affiliations.organization_id` + `institution_id` + `season` | Sim | 1 : N filiações | Fonte única agremiação ↔ organização |
| Campeonato | `competitions.organization_id` + `season` | Sim | 1 : N campeonatos | Única por (`organization_id`, `name`, `season`) |
| Sede / campo | `venues.organization_id` | Não | 1 : N sedes | Também pode pertencer a agremiação |

FKs de banco confirmadas no schema inicial/evolutivo: `affiliation_windows`,
`competitions`, `institution_affiliations`, `organizations.parent_id` e
`organization_seasons` (changeset 027).

---

## 5. Relações lógicas (sem FK)

| Relacionada | Caminho | Leitura |
| :--- | :--- | :--- |
| Temporada | `organization_seasons`, `affiliation_windows`, `institution_affiliations`, `competitions` | A Temporada só aparece em tabelas com escopo de temporada |
| Agremiação | `institution_affiliations` (`institution_id` + `organization_id`) | Relação por filiação, válida na temporada |
| Equipe | `teams.institution_id` → `institutions` → filiação | Times chegam à organização pela agremiação |
| Pessoa (presidente) | `organizations.president_cpf` | Sem FK para `persons`; campo denormalizado |

---

## 6. A pergunta direta: "a Organização depende da Temporada?"

**Não na identidade.** `organizations` não tem coluna de temporada nem FK para
`seasons`. A dependência temporal existe nos registros dependentes:

```
                    ┌──────────────────────────┐
                    │        TEMPORADA         │
                    └────────────┬─────────────┘
                                 │ (season)
        ┌────────────────────────┼─────────────────────────┐
        ▼                        ▼                         ▼
 organization_seasons   affiliation_windows   institution_affiliations
        │                        │                         │
        └────────────────────────┴─────────────────────────┘
                                 │ organization_id
                                 ▼
                          ┌──────────────┐
                          │ ORGANIZAÇÃO  │
                          └──────────────┘
```

Isso é coerente com o ADR-028: a temporada é a raiz do domínio, mas a **identidade**
das entidades permanece estável entre temporadas; o que é por temporada são os
registros (`*_seasons`, filiações, janelas, campeonatos).

---

## 7. Histórico do modelo

| Mudança | Efeito |
| :--- | :--- |
| `institution_organizations` (legado) | Substituída por `institution_affiliations` (changeset 021) |
| `teams.organization_id` | Removida: times pertencem 100% a instituições (changeset 020) |
| `organization_seasons` | Criada no changeset 027 (ADR-028) |

**Ponto de atenção:** `InstitutionOrganizationRepository` ainda fixa a temporada
`"2026"` no código, fora do modelo de temporada como raiz.

---

## 8. Como ler o diagrama interativo

1. A **Organização** é o nó central.
2. À esquerda, o que ela **depende de**; à direita, quem **depende dela**.
3. Embaixo (linha tracejada), as **relações lógicas sem FK**.
4. Clique em qualquer nó para ver detalhes, cardinalidade, regras e observações.
5. Cada aresta mostra o rótulo da coluna/relação quando o nó está selecionado.

---

## 9. Próximas entidades

O modelo crescerá por entidade, seguindo a mesma estrutura. Candidatas naturais:
Agremiação, Temporada, Campeonato, Equipe, Pessoa. Documentada a seguinte, esta
permanece como referência.
