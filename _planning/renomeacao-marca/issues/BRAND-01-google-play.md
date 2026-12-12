# BRAND-01: Trocar a marca na Google Play Store

> **Type:** ops
> **Status:** open
> **Effort:** renomeacao-marca
> **Repo(s):** flag_public_app, flag_referee_app, flag_platform_infra
> **Blocks:** BRAND-02 (P4)
> **Blocked by:** publicação do AAB com o nome novo
> **Origin:** ADR-027 (P0.5)

## Contexto

As fichas da Play Store ainda exibem a marca antiga. O package ID **não muda**; a troca é de
ficha (título e assets) e de binário já renomeado. O acesso ao Play Console é manual.

## Pré-requisitos

- [ ] AAB assinado e publicado na track interna com o código renomeado
      (`flag_public_app` 0.16.0+21 e `flag_referee_app` 1.3.10+20).
- [ ] Assets do P2 aprovados.
- [ ] Textos abaixo aprovados.

## App público (`br.com.flagplatform.flag_public_app`)

| Campo | Ação |
|---|---|
| Título (máx. 30) | **Flag Play Brasil** (verificar o título atual no Console) |
| Descrição curta (máx. 80) | Ver §Descrições |
| Descrição completa (máx. 4000) | Ver §Descrições |
| Ícone 512×512 | Subir `flag_public_app/assets/icon/play_store_icon.png` |
| Feature graphic 1024×500 | Subir `flag_public_app/assets/icon/feature_graphic.png` |
| Screenshots (telefone/tablet) | Atualizar as que exibem a marca antiga ou a app bar antiga |
| Política de privacidade / e-mail | Conferir se citam a marca antiga |
| Nome do desenvolvedor | Verificar no Console (mudança administrativa) |

## App do árbitro (`br.com.flagplatform`)

| Campo | Ação |
|---|---|
| Título (máx. 30) | **Flag Play Árbitros** |
| Descrição curta/completa | Ver §Descrições |
| Ícone 512×512 | Subir `flag_referee_app/assets/icon/play_store_icon.png` |
| Feature graphic 1024×500 | Subir `flag_referee_app/assets/icon/feature_graphic.png` |
| Screenshots | Atualizar as que exibem a marca antiga |

## Descrições (rascunho para aprovação)

**App público**

- Curta (75): `Campeonatos, jogos ao vivo, classificação e estatísticas de Flag Football.`
- Completa:

```text
O Flag Play Brasil reúne em um só lugar tudo o que acontece nos campeonatos de Flag Football:
jogos, resultados, classificação, estatísticas e playoffs.

🏈 Acompanhe os campeonatos
- Calendário de jogos por data, rodada e competição.
- Times, elencos e informações de cada partida.
- Filtros por modalidade, gênero e categoria.

📡 Match Center ao vivo
- Placar atualizado em tempo real.
- Lance a lance da partida (durante o piloto, essa funcionalidade pode não estar disponível).

📊 Classificação e estatísticas
- Tabela por grupo, conferência ou geral.
- Critérios de desempate exibidos.
- Líderes de estatísticas e chaveamento dos playoffs.

O app é público: não é necessário criar conta para acompanhar os campeonatos.

Flag Play Brasil — o app do torcedor de Flag Football.
```

**App do árbitro**

- Curta: `Check-in, operação de partida e súmula eletrônica para árbitros de Flag Football`
- Completa:

```text
O Flag Play Árbitros é o app de campo para árbitros, mesários e delegados de Flag Football.

🧾 Operação da partida
- Check-in de atletas com foto, documento e número da camisa.
- Quórum mínimo por equipe e validação da escalação.
- Registro de lances, placar, relógio e controle disciplinar.

📡 Em tempo real
- Placar e parciais consolidados no banco oficial.
- Sincronização com o app público para o torcedor acompanhar ao vivo.

🔐 Acesso restrito
- Árbitros, mesários e delegados designados para a partida.

Flag Play Árbitros — a mesa oficial na palma da mão.
```

## Execução

1. Publicar o AAB renomeado na track interna e validar no aparelho.
2. No Play Console, atualizar título e assets do app público; salvar e enviar para revisão.
3. Repetir no app do árbitro.
4. Promover para produção somente após a aprovação do Google.

## Validação

- [ ] Título novo visível nas duas fichas.
- [ ] Ícone, feature graphic e screenshots atualizados.
- [ ] Binário publicado com launcher, Sobre e título novos.
- [ ] Nenhuma ficha mencionando a marca antiga.
