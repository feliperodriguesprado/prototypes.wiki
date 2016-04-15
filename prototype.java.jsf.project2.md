Protótipo criado para testar as seguintes tecnologias:

* JSF
* Primefaces
* Bean validation (Hibernate)
* CDI (Jersey)
* JPA (Eclipse Link)

Para o armazenamento dos dados está sendo utilizado o PostgreSQL. O deploy do projeto está sendo feito no servidor de aplicação Glassfish 4.1 que contém também a configuração para controlar as conexões do sistema com o banco de dados conforme os passos a seguir:
    
**Passo 1:** Criar um pool de conexões. Para isso basta ir na opção _Resources > JDBC > JDBC Connection Pools_ e escolher a opção _New_ conforme demonstra a Figura 1.
    
![Figura 1](https://github.com/feliperodriguesprado/prototypes/blob/master/documents/datasource_postgresql_glassfish/step_1.png)
_Figura 1_

**Passo 2:** Após clicar no botão novo basta informar os campos _Pool Name_, _Resource Type_ e _Database Driver Vendor_ conforme a Figura 2.

![Figura 2](https://github.com/feliperodriguesprado/prototypes/blob/master/documents/datasource_postgresql_glassfish/step_2.png)
_Figura 2_



