# I - Anexos

## I.1. Infraestrutura banco de dados como serviço no AWS Amazon RDS

1. Requisitos
Serão necessários a disponibilização de 4 bancos de dados como serviço da Amazon RDS. Para tal você precisa de uma conta na Amazon. Pode até contratar os serviços "elegíveis a gratuidade" em uma região com mais chances de gratuidade, mas fique ciente que pode haver custos. 
* Oracle
* SQLServer
* PostgreSQL
* MySQL

1.1. Opcionais
Você pode montar a infraestrutura de banco de dados local a sua máquina. Todos os instaladores de banco de dados estão disponíveis na internet com pelo menos uma versão demonstração. Se optar por montar sua própria infraestrutura, não esqueça de manter a compatibilidade das ferramentas

2. Especificação

| Db Instance Identifier | Engine Option       | Master Username | Senha     |
|------------------------|---------------------|-----------------|-----------|
| db-treina-oracle       | Oracle              | master          | Secret123 |
| db-treina-sqlserver    | Microsoft SQLServer | master          | Secret123 |
| db-treina-postgres     | PostgreSQL          | master          | Secret123 |
| db-treina-mysql        | MySql               | master          | Secret123 |

Observações:
* Todos as instâncias podem ser solicitadas como

2.1. Passo-a-passo

1. Clique no link da console AWS para os serviços RDS [[https://console.aws.amazon.com/rds/home?region=us-east-1]]

2. Clique no link do menu lateral "instances" e navegue para a página que permite você visualizar as instâncias existentes e lançar novas instâncias de banco de dados como serviço https://console.aws.amazon.com/rds/home?region=us-east-1#dbinstances:
3. Clique no botão para criar uma nova instância de banco de dados como serviço **Launch Db Instance**
4. Escolha a **engine** do banco de dados conforme banco de dados desejado

  4.1. Caso sua escolha seja *Oracle* Então

  4.1.1. Clique na opção "Only enable options elegible for RDS free Usage Tier" para garantir a possibilidade de gratuidade do serviço e em seguida no botão "Next" para prosseguir

  4.1.2. Configure e dispare a instância RDS de banco de dados engine Oracle com os parâmetros abaixo e em seguida clique no botão "Launch DB Instance" para criar a base

| Parametro              | Configuração                               | Obs                 |
|------------------------|--------------------------------------------|---------------------|
| License model          | bring-your-own-license                     |                     |
| db-instance-class      | db.t2.micro - 1 vCPU, 1 GiB RAM            |                     |
| db-engine-version      | oracle-se 11.2.0.4.v14                     | prefira 11 e não 12 |
| DB Instance Identifier | dbtreina-oracle                            |                     |
| Master Username        | master                                     |                     |
| Master Password        | Secret123                                  |                     |
| Public accessibility   | Yes                                        |                     |
| Database Name          | treinasql                                  |                     |
| Database Port          | 1521                                       |                     |
| Database Name          | treinasql                                  |                     |
| Option Group           | default:oracle-se-11-2                     |                     |
| Character set name     | AL32UTF8                                   |                     |
| Backup retention period| 0 days                                     |                     |
| Monitoring             | Disable enhanced monitoring                |                     |

  4.2. Caso sua escolha seja *Microsoft SQLServer* Então
  4.2.1. Clique na opção "Only enable options elegible for RDS free Usage Tier" para garantir a possibilidade de gratuidade do serviço e em seguida no botão "Next" para prosseguir

  4.3. Caso sua escolha seja *PostgreSQL* Então

  4.3.1. Clique na opção "Only enable options elegible for RDS free Usage Tier" para garantir a possibilidade de gratuidade do serviço e em seguida no botão "Next" para prosseguir

  4.4. Caso sua escolha seja *MySQL* Então
      4.4.1. Clique na opção "Only enable options elegible for RDS free Usage Tier" para garantir a possibilidade de gratuidade do serviço e em seguida no botão "Next" para prosseguir


***
[voltar](https://github.com/josemarsilva/treina-sql-I/wiki/1.-Introdu%C3%A7%C3%A3o)
