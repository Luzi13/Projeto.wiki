<img src="https://github.com/user-attachments/assets/a88b2386-5dec-48b5-be4b-d80813276bac" alt="IMG-20241128-WA0052" width="280"/>


# Sistema de gestão de Supermercado 
## Levantamento de Requisitos

*CONTROLE DE MUDANÇA E VERSÃO*
|Versão|Data|Mundança|Responsável|
|------|---|---------|-------|
|00.01|29/NOV/2024|Criação da Documentação |Analista|
|00.02|29/NOV/2024|Registro dos Requisitos|Analista|
|00.03|29/NOV/2024|Revisão dos Requisitos com Cliente|Analista /Gerente|
|00.04|29/NOV/2024|Inclusão do Protótipos de Interface|Analista|
|00.05|29/NOV/2024|Versão revisada|Analista|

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

### Entrada:Fluxo Principal:

1. O operador acessa o módulo de Gestão de Clientes.
2. Seleciona a ação desejada: cadastrar, modificar ou excluir clientes.
3. Insere as informações necessárias (nome, endereço, e-mail, telefone, etc.).
4. Confirma a operação.
5. O sistema valida e armazena os dados.
6. Uma mensagem de sucesso é exibida.

### Fluxo Alternativo:

* ### A1. Dados inválidos:



















