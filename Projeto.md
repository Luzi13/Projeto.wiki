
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

Este documento descreve e especifica as necessidades do supermercado Avistão Ltda. que devem ser atendidas pelo produto Sistema de Estoque, bem como definir para os desenvolvedores o produto a ser feito.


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

Descrição:Os produtos terão um cadastro completo, especificando o código do produto, descrição (exemplo: sabão em pó, Ypê), categoria (exemplo: limpeza), validade e preço. Este caso de uso descreve como será o cadastro das mercadorias no sistema.

Ator Principal: Operador de Estoque.
Atores Secundários: Gerente.

**Pré-condições:**
O operador deve estar logado no sistema.

### **RF. 2: Listar Produtos:**

**Descrição**: Ao cadastrar os produtos, eles serão direcionados para o banco de dados e ao solicitar, ele listará as mercadorias de forma organizada. Este caso de uso descreve como o usuário irá visualizar seu estoque.


Ator principal: Operador de Estoque
Atores Secundários: Gerente

### **RF. 3: Notificação:**
  
**Descrição**: O usuário receberá uma notificação informando que há um produto necessitando de reposição.

**Ator principal:** Operador de Estoque
**Atores Secundários**: Gerente

# 5. Requisitos Não Funcionais
### RNF. 1: Software

O sistema será desenvolvido para operar exclusivamente em sistemas operacionais Windows.

Justificativa: A escolha do Windows como plataforma de execução se deve à alta compatibilidade com os dispositivos de ponto de venda (PDVs) e leitores de código de barras já utilizados no mercado.

### RNF. 2: Linguagem de Programação

(a linguagem discutiremos depois!)

# 6. Casos de Uso


<img src="https://github.com/user-attachments/assets/40c9cc42-46a4-41f4-ad38-13524d3d8f69" height="600" />


## Diagrama de Classe
![projeto warlles drawio](https://github.com/user-attachments/assets/bfe61610-6ae2-4ba7-b03f-adb174fda6be)

