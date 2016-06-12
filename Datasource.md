##auto-configure
Spring Boot can auto-configure embedded H2, HSQL and Derby databases. 
You need a dependency on spring-jdbc for an embedded database to be auto-configured. In this example it’s pulled in transitively via spring-boot-starter-data-jpa

##production database
Production database connections can also be auto-configured using a pooling DataSource
`
IN application.properties
spring.datasource.url=jdbc:mysql://localhost/test
spring.datasource.username=dbuser
spring.datasource.password=dbpass
spring.datasource.driver-class-name=com.mysql.jdbc.Driver
`

##JNDI DataSource
spring.datasource.jndi-name=java:jboss/datasources/customers

## JDBC Template
JdbcTemplate and NamedParameterJdbcTemplate classes are auto-configured and you can @Autowire  
 
`   
    private final JdbcTemplate jdbcTemplate;

    @Autowired
    public MyBean(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }
`