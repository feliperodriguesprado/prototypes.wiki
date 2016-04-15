Protótipo criado para testar as seguintes tecnologias:

* JSF (Mojarra)
* Primefaces
* Bean validation (Hibernate)
* CDI (Weld)
* JPA (Eclipse Link)
* Model mapper

Para o armazenamento dos dados está sendo utilizado o banco de dados PostgreSQL. O _deploy_ do projeto está sendo feito no servidor de aplicação Glassfish 4.1 que contém também a configuração para controlar as conexões do sistema com o banco de dados conforme os passos a seguir:
    
**Passo 1:** Criar um _JDBC Connections Pool_ através da opção _Resources > JDBC > JDBC Connection Pools_ e clicar no botão _New_ conforme demonstra a Figura 1.
    
![Figura 1](https://github.com/feliperodriguesprado/prototypes/blob/master/documents/datasource_postgresql_glassfish/step_1.png)
_Figura 1_

**Passo 2:** Após clicar no botão _New_ basta informar os campos _Pool Name_, _Resource Type_ e _Database Driver Vendor_ conforme a Figura 2.

![Figura 2](https://github.com/feliperodriguesprado/prototypes/blob/master/documents/datasource_postgresql_glassfish/step_2.png)
_Figura 2_

**Passo 3:** Após informar os dados, pressione o botão _Next_ e preencha o restante das informações conforme a Figura 3, 4 e 5 para finalizar a criação do _JDBC Connections Pool_.

![Figura 3](https://github.com/feliperodriguesprado/prototypes/blob/master/documents/datasource_postgresql_glassfish/step_3_part_1.png)
_Figura 3_

![Figura 4](https://github.com/feliperodriguesprado/prototypes/blob/master/documents/datasource_postgresql_glassfish/step_3_part_2.png)
_Figura 4_

![Figura 5](https://github.com/feliperodriguesprado/prototypes/blob/master/documents/datasource_postgresql_glassfish/step_3_part_3.png)
_Figura 5_

As propriedades informadas na Figura 5 foram baseadas na documentação do PostgreSQL, [clique aqui](https://github.com/feliperodriguesprado/prototypes/blob/master/documents/datasource_postgresql_glassfish/connection_pools_and_data_sources.pdf) para acessar.

**Passo 4:** Em seguida é necessário criar um _JDBC Resources_ com referência para o _JDBC Connections Pool_ criado anteriormente. Para isso bastar navegar até a opção _Resources > JDBC > JDBC Resources_ e clicar na opção _New_ conforme demonstra a Figura 6.

![Figura 6](https://github.com/feliperodriguesprado/prototypes/blob/master/documents/datasource_postgresql_glassfish/step_4.png)
_Figura 6_

**Passo 5:** Por fim basta preencher as informações conforme demonstra a Figura 7.

![Figura 7](https://github.com/feliperodriguesprado/prototypes/blob/master/documents/datasource_postgresql_glassfish/step_5.png)
_Figura 7_

Para utilizar a conexão através do sistema basta adicionar no arquivo de configuração do JPA na _tag_ `<jta-data-source>` o nome informado no campo _JNDI Name_ do **Passo 5**, conforme demonstra a Figura 8.

![Figura 8](https://github.com/feliperodriguesprado/prototypes/blob/master/documents/datasource_postgresql_glassfish/jpa_configuration_file.png)
_Figura 8_

É necessário também adicionar o _driver JDBC_ do PostgreSQL no Glassfish, para isso basta fazer o download do _driver JDBC_ e colocá-lo dentro da pasta `glassfish/glassfish4/glassfish/modules/autostart`.


# Referências
https://luizgustavoss.wordpress.com/2010/03/17/criando-um-datasource-mysql-no-glassfish/
http://www.postgresql.org/docs/7.4/static/jdbc-datasource.html