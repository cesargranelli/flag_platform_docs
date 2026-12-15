# Kickster Web — propostas para revisão

15 de dezembro de 2026 · Estudo visual para desktop · Pendente de validação

O ADR-026 separa o Console administrativo do Portal esportivo. As imagens são simulações com dados fictícios. Na implementação, usar a marca oficial e manter o seletor de temporada consistente no cabeçalho, inclusive em Organizações.

## Console

### 1. Início

Dar prioridade às contas em análise. Sem pendências, recolher o destaque e manter o acesso a Aprovações com a contagem zerada.

![Visão geral com acesso direto às contas pendentes](01-console-inicio.png)

### 2. Organizações

Trocar a grade de até três colunas por cartões em linha. Alinhar nome, tipo e situação para facilitar a comparação. Colocar “Novo” junto ao título quando houver permissão. Em larguras menores, permitir que os filtros ocupem outra linha.

O menu em organization_list_screen.dart usa “Excluir”. A rota DELETE em OrganizationApi.java chama a desativação e OrganizationService.java define INACTIVE. Usar “Desativar” também na confirmação e na mensagem de sucesso. Manter “Reativar” para cadastros inativos.

![Organizações com filtros e situação alinhada](02-console-organizacoes.png)

### 3. Aprovações

O toque no cartão em approval_list_screen.dart não executa ação. Abrir a análise ao selecionar uma conta. Preservar a busca e a posição da lista, manter a confirmação antes de aprovar ou recusar e devolver o foco à lista ao fechar. Em telas estreitas, abrir a análise em uma superfície própria.

![Fila de contas com painel de análise](03-console-aprovacoes.png)

### 4. Nova temporada

Em season_create_screen.dart, apresentar “Próxima” e “Ativa” sem os códigos internos. Explicar a opção abaixo do campo, incluindo a regra de uma única temporada ativa. Mostrar erros junto ao campo correspondente e manter cadastro e edição separados.

![Cadastro com datas e explicação do status](04-console-nova-temporada.png)

## Portal

### 5. Nova competição

Mostrar os quatro formatos com diagramas. A imagem representa uma escolha já feita. Exibir apenas as etapas aplicáveis, permitir navegação livre e criar a competição ao final.

![Escolha de Grupos + Playoffs](05-portal-nova-competicao.png)

### 6. Configuração de competição existente

Permitir acesso direto a cada área. A prévia de distribuição é uma proposta. Identificar estimativas antes do sorteio e mostrar quantidades reais quando os grupos forem desiguais.

![Prévia de quatro grupos com quatro times cada](06-portal-agrupamento.png)

## Validação antes da adoção

- Exibir o título recebido por AppScreen. Preservar Plus Jakarta Sans, azul #083879 e bordas #E3E7EC.
- Validar filtros com zoom de 200%, nomes longos e navegação por teclado. Garantir foco visível e nomes acessíveis nos botões de ícone.
- Em branco, avaliar #166534 e #C62828 para textos de ação. Os tons atuais de sucesso e perigo têm contraste aproximado de 2,29 e 4,23 para 1. Manter rótulos de situação além da cor.
- Conferir carregamento, ausência de resultados, falha e acesso somente para leitura. Validar primeiro em Organizações e Aprovações antes de propagar mudanças ao Portal.
