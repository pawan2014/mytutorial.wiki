# Spring Notes

## Impotant  annotation
@Configuration
@EnableAutoConfiguration
@ComponentScan

* above 3 can also be replaced with @SpringBootApplication
* Main application class should be in a root package above other classes.it implicitly defines a base “search package” for certain items

You don't need all the configuration in one class. The @Import annotation can be used to import additional configuration classes. 