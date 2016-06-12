# Spring Profiles
Segregate parts of your application configuration and make it only available in certain environments. Any bean with @Component or @Configuration can be marked with @Profile to limit when it is loaded
`@Configuration
@Profile("production")
public class ProductionConfiguration {`

Use property *spring.profiles.active* to specify which profile is active. you can specify this in the application profile or on command line like 
`--spring.profiles.active=dev,hsqldb`
`spring.profiles.active=dev,hsqldb`


> `spring.profiles.include` : profile-specific properties that add to the active profiles rather than replace them

:-1:  TODO: find out more on this

