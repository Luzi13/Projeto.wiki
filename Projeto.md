<img src="https://github.com/user-attachments/assets/a88b2386-5dec-48b5-be4b-d80813276bac" alt="IMG-20241128-WA0052" width="280"/>


# Sistema de gestão de Supermercado 
## Levantamento de Requisitos

*CONTROLE DE MUDANÇA E VERSÃO*
|Versão|Data|Mundança|Responsável|
|------|---|---------|-------|
|00.01|29/NOV/2024|Criação da Documentação |
|00.02|29/NOV/2024|Registro dos Requisitos|
|00.02|29/NOV/2024|Registro dos Requisitos|
|00.02|29/NOV/2024|Registro dos Requisitos|
|00.03|29/NOV/2024|Revisão dos Requisitos com Cliente|
|00.04|29/NOV/2024|Inclusão do Protótipos de Interface|
|00.05|29/NOV/2024|Versão revisada|

##  Responsavel

|Nome|Função|
|----|------|
|Nailine Alves|Frontend|
|Marielle Katheen|Backend|
|Luziele Maria|Frontend|
|Lanna Jéssica|Analista|
|Antonia Micaely|Frontend|

              Índice

1. Visão Geral do Produto..........5
2. Premissas..........5
3. Restrições.........5
4. Requisitos Funcionais..........6
5. Requisitos Não Funcionais..........9
6. Caso de Uso...............10


# 1. Visão Geral do Produto

Este documento contém a especificação de requisitos para o sistema WEB
(Sistema de Gestão de Supermercado), sendo uma solução completa e integrada projetada para otimizar e gerenciar algumas funcionalidades de um supermercado, desde o controle de estoque até o controle de vendas. Este sistema visa melhorar a eficiência operacional, reduzir empecilhos, aumentar a satisfação do cliente e impulsionar as vendas.

# 1.1  Situação atual
O cliente utiliza arquivos físicos sem controle da gestão e problemas com a organização de produtos no estoque.

# 1.2 Situação proposta
Gerenciamento de estoque: armazenar informações detalhadas sobre cada item no estoque, incluindo descrição, preço, quantidade disponível e categoria do banco de dados.
Gerenciamento de vendas: cadastrar, modificar e excluir compras do sistema.

# 2. Premissas
* ### Produtos disponíveis no estoque:
O sistema assume que o estoque de produtos será constantemente atualizado e que o supermercado tem uma base de dados confiável sobre a disponibilidade de produtos.
* ### Cadastro de produtos:
O sistema assume que todos os produtos terão um cadastro completo com informações como nome, preço, código de barras, categoria, validade (para perecíveis), e outras características importantes.

* ### Processamento de pagamentos:
O sistema presume que os métodos de pagamento (cartões, dinheiro,    transferências bancárias) serão integrados ao sistema de checkout, e que transações financeiras serão registradas de forma segura e eficiente.

* ### Desempenho do sistema:
O sistema presume que o software e o hardware serão capazes de lidar com o volume esperado de transações e usuários simultâneos sem comprometer a performance.

# 3. Restrições
* ### Gestão de Estoque:
Quantidade mínima e máxima de produtos: Definir limites de estoque para garantir que não haja falta ou excesso de produtos.

* ### Limitações de Infraestrutura de Rede
O sistema depende de uma rede estável para comunicação entre os diversos módulos (PDV, estoque, financeiro, etc.).

* ### Capacidade de Processamento
O sistema deve ser capaz de lidar com uma quantidade limitada de transações por segundo (TPS), especialmente durante picos de movimento, como em promoções ou períodos de alto fluxo (ex: Black Friday, Natal).

* ### Segurança e Privacidade
Acesso controlado aos dados dos clientes: Restringir quem pode acessar informações sensíveis dos clientes (como CPF, histórico de compras, etc.) para garantir a privacidade dos dados e evitar vazamentos de informações.

# 4. Requisitos Funcionais
* ### RF. 1: Gestão de Estoque:
Descrição:Monitoramento e atualização em tempo real das quantidades de produtos em estoque .Este caso de uso descreve como o sistema permite o monitoramento e a atualização em tempo real das quantidades de produtos em estoque, além de gerar relatórios para auxiliar na tomada de decisão.

Ator Principal: Operador de Estoque
Atores Secundários: Gerente, Sistema de Fornecedores
Pré-condições:

* O operador deve estar autenticado no sistema.
* O banco de dados de produtos deve estar previamente populado

Entrada: Fluxo Principal:

1. O operador acessa o módulo de Gestão de Estoque.
2. Seleciona a opção para registrar produtos recebidos.
3. Insere as informações do produto: nome, código, quantidade recebida, data de entrada.
4. Confirma o registro.
5. O sistema atualiza o banco de dados com as informações fornecidas.
6. Um relatório atualizado é gerado com os níveis de estoque, destacando produtos em excesso ou em falta.

Pós-condições:

* O estoque é atualizado no banco de dados.
* Relatórios estão disponíveis para análise.

* ### RF. 2:  Gestão de Clientes:
Descrição: O objetivo é melhorar a satisfação do cliente, aumentar a retenção de clientes e, por fim, impulsionar o crescimento e a rentabilidade da empresa. Isso envolve a coleta, análise e uso de dados de clientes para fornecer um atendimento personalizado e eficaz.

Ator Principal: Operador de Cadastro
Atores Secundários: Gerente

* O operador deve estar autenticado.
* O cliente deve fornecer informações válidas.

Entrada:Fluxo Principal:

1. O operador acessa o módulo de Gestão de Clientes.
2. Seleciona a ação desejada: cadastrar, modificar ou excluir clientes.
3. Insere as informações necessárias (nome, endereço, e-mail, telefone, etc.).
4. Confirma a operação.
5. O sistema valida e armazena os dados.
6. Uma mensagem de sucesso é exibida.

Fluxo Alternativo:

* ### A1. Dados inválidos:

1. O sistema verifica inconsistências nos dados inseridos.
2. Exibe uma mensagem de erro e solicita correção.
3. Após correção, o processo retorna ao passo 4 do fluxo principal

Processo: Armazenamento de dados em um banco de dados centralizado e seguro.

Saída: Pós-condições:

* O banco de dados de clientes é atualizado com sucesso.
* Se precisar de mais casos de uso ou detalhes adicionais, posso complementar.

* ### RF 3: Gestão de vendas

Descrição:A Gestão de Vendas é o processo de monitorar e administrar todas as atividades relacionadas à venda de produtos no supermercado.

Entrada: Dados de Produtos: Informações detalhadas sobre os produtos, como descrições, preços, códigos de barras e categorias.

Processo: Armazenamento seguro de todas as transações de vendas no banco de dados.

Saída: Dados sobre o desempenho de vendas que podem ser usados para otimizar operações e campanhas de marketing. 

* ### RF. 4: Atendimento ao Cliente:
Descrição: O objetivo é garantir que os clientes tenham uma experiência positiva e que suas necessidades sejam atendidas de maneira eficiente e eficaz.

Entrada: Informações de Clientes: Detalhes de contato, histórico de compras e dados de programas de fidelidade.

Processo:Coleta de perguntas e problemas apresentados pelos clientes através de vários canais de comunicação. 

* ### RF.5:Gestão de Caixas

Descrição: é o processo de controlar e administrar as operações dos pontos de venda (POS) no supermercado.O objetivo é assegurar que todas as transações sejam realizadas de maneira eficiente, segura e precisa, proporcionando uma boa experiência de compra aos clientes.

Entrada: Pedidos dos Clientes: Informações sobre os pedidos realizados, incluindo detalhes dos produtos, quantidades e valores totais.

Processo: O cliente seleciona os produtos e procede para o pagamento.

Saída: Confirmação de Pedido: Envio de confirmação de pagamento e detalhes do pedido para o cliente, incluindo fatura digital.

* ### RF. 6: Gestão de Pedidos:

Descrição: O processamento e acompanhamento dos pedidos feitos pelos clientes através do site. O objetivo é garantir que os pedidos sejam tratados de maneira eficiente, precisa e rápida, proporcionando uma experiência de compra positiva para os clientes.

Entrada: Inventário: Informações atualizadas sobre a disponibilidade dos produtos em estoque.

Processo: O cliente navega no site, seleciona produtos e finaliza a compra.
O sistema confirma a disponibilidade dos produtos e calcula o valor total do pedido.

Saída: Confirmação de Pedido: Envio de confirmação de pedido para o cliente, detalhando os produtos adquiridos, valores e informações total.

# 5. Requisitos Não Funcionais
O sistema funcionará somente em sistemas operacionais Windows.

* ### RNF. 1: Software
O sistema será desenvolvido para operar exclusivamente em sistemas operacionais Windows.

Justificativa: A escolha do Windows como plataforma de execução se deve à alta compatibilidade com os dispositivos de ponto de venda (PDVs) e leitores de código de barras já utilizados no mercado, além de ser amplamente suportado por sistemas de gestão já existentes.

O banco utilizado será o PostgreSQL 8.2.4
Foi escolhido apesar de ser gratuito é muito confiável.

* ### RNF. 2: Linguagem de Programação
O Sistema será feito PHP, que é linguagem de programação muito utilizada no desenvolvimento de WEB sites.

Justificativa: A escolha do PHP se deve à sua ampla utilização em aplicações web e facilidade de integração com sistemas de banco de dados, como o PostgreSQL. Além disso, a grande comunidade de desenvolvedores e recursos online torna o PHP uma linguagem eficiente e de baixo custo para o desenvolvimento do sistema.

* ### RNF. 3: Hardware

A máquina servidora do banco de dados será a utilizada no Laboratório de Inteligência Artificial e Automação.

Justificativa: O servidor dedicado foi escolhido para garantir alto desempenho e confiabilidade, com capacidade para suportar o processamento de grandes volumes de transações diárias e garantir a disponibilidade contínua do sistema, sem interrupções.

# 6. Caso de Uso 


























