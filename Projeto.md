
<img src="https://github.com/user-attachments/assets/58bcdbd3-3395-4b6d-afa1-8c59344e296a" alt="IMG-20241128-WA0052" width="280"/>

# Sistema de Estoque
## Levantamento de Requisitos

*CONTROLE DE MUDANÇA E VERSÃO*
|Versão|Data|Mundança|
|------|---|---------|
|00.01|29/NOV/2024|Criação da Documentação |
|00.02|||
|00.02|||
|00.02|||
|00.03|||
|00.04|||
|00.05|||

##  Equipe

|Nome|Função|
|----|------|
|Nailine Alves(Líder)|Frontend|
|Marielle Katheen|Backend|
|Luziele Maria|Frontend|
|Lanna Jéssica|Documentação|
|Antonia Micaely|Frontend|

# 1. Visão Geral do Produto

Este documento contém a especificação de requisitos para um sistema WEB de Gerenciamento de Estoque de um supermercado, que visa melhorar a organização das mercadorias e na automação do Mercadinho Avistão, reduzindo erros manuais e ajudando a tomar decisões baseadas em dados sobre reposição e movimentação de produtos, aumentando assim, a eficiência no trabalho dos funcionários.


# 1.1  Situação atual

*O cliente utiliza arquivos físicos em papéis, sem o controle de armazenamento das reposições, problemas na organização dos produtos no estoque, sem controle de vendas e compras, sem controle dos clientes e correndo alto risco de perdas, como rasgar e molhar.

# 1.2 Situação proposta

*Um sistema que propõe automatizar o armazenamento e auxiliar na organização das mercadorias em estoque. 

# 2. Princípio
* ### Cadastro de produtos:

O sistema assume que todos os produtos terão um cadastro completo com informações como nome, código de barras e categoria.

* ### Listar os produtos:

O sistema promete listar todos os produtos que estão disponíveis em estoque.

* ### Notificação:

O sistema promete notificar o usuário quando houver a necessidade de reposição.

# 3. Restrições
* ### Criptografia de dados sensíveis
Proteger senhas e informações confidenciais dos usuários.

# 4. Requisitos Funcionais
* ### RF. 1: Cadastro de produtos:

Descrição: Os produtos terão um cadastro completo, especificando o código do produto, descrição (exemplo: sabão em pó, Ypê), categoria (exemplo: limpeza), validade e preço. Este caso de uso descreve como será o cadastro das mercadorias no sistema.

Ator Principal: Operador de Estoque.
Atores Secundários: Gerente.

* O operador deve estar autenticado no sistema.
* O banco de dados de produtos deve estar previamente populado.

1. O operador acessa o módulo de Gestão de Estoque.
2. Seleciona a opção para registrar produtos recebidos.
3. Insere as informações do produto: nome, código, quantidade recebida e a categoria.
4. Confirma o registro.
5. O sistema atualiza o banco de dados com as informações fornecidas.
Pós-condições:

* O estoque é atualizado no banco de dados.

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


























