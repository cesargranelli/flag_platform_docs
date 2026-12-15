# Console · Avaliação de UX/UI para desktop

Recomendação de 15/12/2026. Avaliação heurística do código de flag_console_web e dos [conceitos anteriores](../console-conceitos-2026-12/README.md). Os exemplos são fictícios e independentes. Ainda não houve teste com administradores.

## Escolha

Evoluir o Kickster atual. Manter Plus Jakarta Sans, azul #083879, superfícies brancas, bordas discretas, seletor de temporada e alertas. Para os cinco destinos definidos em lib/routing/app_router.dart, usar navegação superior no desktop. Recolher os links em um menu quando faltar espaço, mantendo a temporada acessível. Usar a marca oficial na implementação.

| Modelo | Vantagem | Limitação para o Console |
| --- | --- | --- |
| Atual | Componentes conhecidos e avisos de contexto | Os quatro atalhos têm o mesmo peso. Falta acesso direto entre módulos no cabeçalho. |
| A · Caixa de entrada | Ações em posição estável durante análise sequencial | A lateral e a fila reduzem a largura dos detalhes. |
| B · Tabela expansível | Permite comparar campos e abrir apenas o item escolhido | A expansão desloca as linhas seguintes. |
| C · Credencial | Foco em uma conta | A identidade gráfica ocupa espaço e oculta os demais pedidos. |

A proposta adota a navegação de B e cartões Kickster em linha. Reservar o painel de A para o caso de a revisão sequencial se mostrar mais eficiente com ações fixas. A barra superior deixa de ser vantajosa se crescer o número de módulos.

## Início

Em home_screen.dart os módulos aparecem em grade. Dar prioridade a pendências somente quando existirem. Em home_view_model.dart a contagem de organizações depende da temporada selecionada. Os totais de usuários e de temporadas são globais. A prévia dos pedidos mais antigos exige carregar registros além das contagens atuais.

![Início com fila e contagens por escopo](inicio.png)

## Aprovações

Em approval_list_screen.dart o toque no cartão não tem efeito. Abrir uma linha por vez e preservar a seleção pelo identificador. A fila já vem em ordem crescente. Explicar a ordem sem sugerir que pode ser invertida. Conectar o filtro de perfil à consulta. Confirmar nome, e-mail e perfil antes de conceder acesso. Trocar perfil é uma operação independente. Informar “Perfil alterado. Conta ainda pendente.”

![Revisão de uma conta no contexto da lista](aprovacoes.png)

## Usuários

Alinhar identidade, perfil e situação. Manter busca e filtros durante a navegação. Usar texto junto ao indicador de cor e identificar o destinatário no nome acessível do menu.

![Registros de usuários em linha](usuarios.png)

## Organizações

Preservar razão social, nome de exibição e emblema real quando disponível. Usar iniciais como alternativa. Alinhar menu, paginação e filtros com Usuários. Explicar o controle de exibição dos cadastros desativados.

![Organizações em linhas comparáveis](organizacoes.png)

## Temporadas

Distinguir a temporada ativa da selecionada. Preservar os avisos de consulta e encerramento de app_screen.dart. Exibir ações conforme permissão e contexto.

![Temporada encerrada em consulta e atalho para a ativa](temporadas.png)

## Validação proposta

Comparar o Console atual e o protótipo em ordem alternada. Pedir que os participantes encontrem a solicitação mais antiga de um presidente, troquem o perfil sem aprovar e consultem uma temporada encerrada antes de voltar à ativa. Medir erros de conta ou temporada, conclusão sem ajuda, tempo e retornos ao Início. Conferir zoom de 200%, foco, teclado e nomes longos. Antes de implementar, uniformizar símbolo, seletor, largura dos filtros e paginação entre as imagens.
