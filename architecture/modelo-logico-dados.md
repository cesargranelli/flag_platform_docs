# Modelo Lógico de Dados — Flag Play Brasil

> **Status:** Vigente
> **Data:** 14 de Dezembro de 2026
> **Diagrama interativo:** [modelo-logico-dados.html](modelo-logico-dados.html)
> **Fonte da verdade técnica:** entidades JPA e changesets Liquibase do `flag_backend`

---

## 1. Objetivo

Este documento descreve o **modelo lógico de dados da plataforma** a partir de um único ponto
inicial central: a **Temporada**. Ele é o primeiro artefato do novo padrão de documentação da
plataforma e serve de mapa de navegação para o restante da documentação de arquitetura.

O par documental é sempre composto por:

| Formato | Papel |
| :--- | :--- |
| **`.md`** (este arquivo) | Documentação escrita: decisões, glossário, inventário e leitura das relações. |
| **`.html`** ([modelo-logico-dados.html](modelo-logico-dados.html)) | Diagrama interativo: exploração visual do mesmo modelo, com busca, filtros e trilha a partir do centro. |

---

## 2. Ponto inicial central: a Temporada

A **Temporada** (`seasons`) é a raiz do domínio (ADR-028). Tudo o que é operado na
plataforma pertence a uma temporada:

```
                                ┌──────────────────────┐
                                │      TEMPORADA       │
                                │      (seasons)       │
                                └──────────┬───────────┘
                                           │
      ┌──────────────┬──────────────┬──────┴───────┬──────────────┬──────────────┐
      ▼              ▼              ▼              ▼              ▼              ▼
 Cadastros      Filiações      Elencos      Campeonatos     Snapshots      Janelas
 por temporada  por temporada  por temporada por temporada   por temporada
```

Quando uma temporada é encerrada, ela vira **histórico somente leitura**: nada é apagado, e a
temporada seguinte começa vazia, com auto-preenchimento opcional apenas de dados cadastrais.

---

## 3. Domínios do modelo

O diagrama agrupa as entidades em cinco domínios, do centro para fora:

| Domínio | Cor | Entidades |
| :--- | :--- | :--- |
| **Raiz** | dourado | `seasons` |
| **Cadastros** | azul | `organizations`, `institutions`, `teams`, `persons`, `users`, `venues` |
| **Temporada** | verde | `organization_seasons`, `institution_seasons`, `team_seasons`, `affiliation_windows`, `institution_affiliations`, `rosters`, `roster_entries` |
| **Competição** | lilás | `competitions`, `conferences`, `divisions`, `competition_teams`, `competition_enrollment_windows`, `competition_standings_rules`, `playoff_configuration` |
| **Disputa** | laranja | `rounds`, `games`, `game_participants`, `check_ins`, `plays`, `standings` |

---

## 4. Leitura das relações principais

### 4.1 Da temporada para os cadastros por temporada

- `seasons` **fotografa** `organization_seasons`, `institution_seasons` e `team_seasons`
  (unicidade por `season` + identidade).
- `seasons` **escopa** `rosters` e as filiações (`affiliation_windows`,
  `institution_affiliations`).
- `seasons` **agrupa** `competitions` pelo código `season`.

### 4.2 Da temporada para a disputa

```
seasons → competitions → rounds → games → plays
                              │        ├── game_participants
                              │        └── check_ins
                              ├── standings
                              ├── conferences → divisions
                              ├── competition_teams
                              └── playoff_configuration
```

### 4.3 Cadeia de identidade esportiva

```
organizations → institutions → teams → rosters → roster_entries → persons
```

- `teams` pertencem a `institutions`; `institutions` se filiam a `organizations`.
- `rosters` pertencem a `teams` e são escopados por temporada
  (opcionalmente por campeonato e modalidade).
- `roster_entries` ligam um elenco a `persons` (atletas).

### 4.4 Jogo como nó de encontro

`games` é o ponto onde vários ramos se cruzam: `competitions`, `rounds`, duas `teams`
(casa/fora), `venues` opcional e, a partir dele, `plays`, `game_participants` e `check_ins`.

---

## 5. Inventário de entidades

| Tabela | Entidade lógica | Domínio |
| :--- | :--- | :--- |
| `seasons` | Temporada | Raiz |
| `organizations` | Organização | Cadastros |
| `institutions` | Agremiação | Cadastros |
| `teams` | Equipe | Cadastros |
| `persons` | Pessoa | Cadastros |
| `users` | Usuário | Cadastros |
| `venues` | Sede / Campo | Cadastros |
| `organization_seasons` | Organização (temporada) | Temporada |
| `institution_seasons` | Agremiação (temporada) | Temporada |
| `team_seasons` | Equipe (temporada) | Temporada |
| `affiliation_windows` | Janela de filiação | Temporada |
| `institution_affiliations` | Filiação | Temporada |
| `rosters` | Elenco | Temporada |
| `roster_entries` | Atleta no elenco | Temporada |
| `competitions` | Campeonato | Competição |
| `conferences` | Conferência | Competição |
| `divisions` | Divisão | Competição |
| `competition_teams` | Inscrição de equipe | Competição |
| `competition_enrollment_windows` | Janela de inscrições | Competição |
| `competition_standings_rules` | Regras de classificação | Competição |
| `playoff_configuration` | Configuração de playoffs | Competição |
| `rounds` | Rodada | Disputa |
| `games` | Jogo | Disputa |
| `game_participants` | Participante do jogo | Disputa |
| `check_ins` | Check-in | Disputa |
| `plays` | Lance | Disputa |
| `standings` | Classificação | Disputa |

---

## 6. Como usar o diagrama interativo

1. **Centro:** a Temporada é o nó fixo do meio; os anéis externos são profundidade de relação
   (BFS) a partir dela.
2. **Clique em um nó:** o painel à direita mostra descrição, tabela, campos principais e as
   conexões navegáveis; a trilha no topo mostra o caminho do centro até o nó.
3. **Busca:** filtra por nome da entidade ou tabela.
4. **Legenda:** clicar em um domínio esconde/mostra o grupo.
5. **Navegação:** arraste o fundo para mover, a rodada do mouse para zoom e os nós para
   reorganizar.

---

## 7. Ciclo de vida

Este par documental substitui progressivamente as análises antigas de modelo de dados da
pasta `architecture/`. Conforme um assunto for **re-documentado** aqui (ou em outro par
`.md` + `.html`), o documento antigo correspondente deve ser **removido**, mantendo a pasta
como fonte única e atual.

Candidatos naturais à consolidação em próximos ciclos:

- `analise-profunda-conflitos-e-incoerencias-modelo-dados.md`
- `avaliacao-profunda-modelo-dados-e-recursos.md`

> Regra de governança: ver [governanca-documentacao.md](governanca-documentacao.md).
