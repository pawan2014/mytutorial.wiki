# Spring Profiles
Segregate parts of your application configuration and make it only available in certain environments. Any bean with @Component or @Configuration can be marked with @Profile to limit when it is loaded
`@Configuration
@Profile("production")
public class ProductionConfiguration {`