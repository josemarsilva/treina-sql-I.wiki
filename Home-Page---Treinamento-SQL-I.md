***

# Índice

* Introdução
  * Objetivo
  * Público alvo
  * Infraestrutura necessária
  * Pré-requisitos de instalação e configuração
* Conceitos de Bancos de Dados


***

# 1. Introdução

## 1.1. Objetivo
O objetivo deste treinamento é proporcionar ao aluno os conceitos de um sistema gerenciador de banco de dados relacional, com ênfase na contato com a linguagem SQL.

## 1.2. Público alvo
O público alvo deste treinamento são: programadores em início de carreira, analistas de testes que necessitam executar testes técnicos através de comandos SQL em  banco de dados e pessoas com noções técnicas de programação que queiram reforçar seu aprendizado de SQL.

## 1.3. Infraestrutura necessária
Com o objetivo de simplificar e facilitar o acesso, a arquitetura escolhida para este treinamento é de banco de dados no ambiente nuvem [Amazon RDS](https://aws.amazon.com/pt/rds/), fazendo que os requisitos mínimos de configuração da máquina do aluno sejam bastante simplificados.

## 1.4. Pré-requisitos de instalação e configuração
* O *aluno* para atender aos pré-requisitos deve:
  * fazer download da ferramenta SQLDeveloper da Oracle, versão compatível ao seu sistema operacional e arquitetura 32/64 bits: [SQLDeveloper](http://www.oracle.com/technetwork/developer-tools/sql-developer/downloads/sqldev-downloads-41-2592723.html)
  * fazer download da ferramenta SQLServer Management Studio Express da Microsoft, versão 2014 e compatível ao seu sistema operacional e arquitetura 64 bits: [SSMS - SQLServer Management Studio Express](https://www.microsoft.com/pt-br/download/details.aspx?id=42299)
  * fazer download da ferramenta pgAdmin 3 da Comunidade, versão 3 ( não baixe a versao 4) e compatível ao seu sistema operacional e arquitetura 32/64 bits: [pgAdmin III](https://www.pgadmin.org/download/)
  * fazer download da ferramenta MySQL Workbench da Comunidade, versão 6.3 (ou superior) e compatível ao seu sistema operacional e arquitetura 32/64 bits: [MySQL Workbench](https://dev.mysql.com/downloads/workbench/)


* O *instrutor* deve :
  * criar o ambiente RDS com banco de dados Oracle, SQLServer, PostgreSQL, MySQL e MariaDb
  * executar os scripts de inicialização de cada um dos ambientes


# 2. Conceitos de Bancos de Dados
## 2.1. Sistema de Gerenciamento de Banco de Dados
O Sistema de Gerenciamento de Banco de Dados (SGBD) é um software que controla o armazenamento, as modificações, e os acessos às informações do banco de dados.

O SGBD atua como interface entre os usuários e as informações armazenadas. Todas as solicitações relativas aos dados do banco de dados são interceptadas, interpretadas, e executadas pelo SGBD. Nenhum acesso aos dados pode ser feito de outra maneira.

Desta forma, o SGBD isola o usuário de todos os detalhes particulares do hardware ou do sistema operacional sendo utilizado, tais como método de acesso e blocagem de disco. A forma de acesso do usuário ao banco de dados não deve mudar quando o hardware ou o sistema operacional mudam.

Existem modelos alternativos para se implementar um SGBD, sendo que os mais comuns são hierárquico, rede, listas invertidas e relacional.

##2.2. Banco de dados relacional
O modelo predominante atualmente é o relacional. Um banco de dados relacional pode ser definido como um banco de dados que aparece ao usuário como uma coleção de tabelas relacionadas, e nada além de tabelas.

Os três elementos de um banco de dados relacional são:
* tabelas
* colunas
* linhas

Colons can be used to align columns.

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |