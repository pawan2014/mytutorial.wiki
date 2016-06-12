# Spring Notes

## Impotant  annotation
@Configuration
@EnableAutoConfiguration
@ComponentScan

* above 3 can also be replaced with `@SpringBootApplication`
* Main application class should be in a root package above other classes.it implicitly defines a base “search package” for certain items

You don't need all the configuration in one class. The `@Import` annotation can be used to import additional configuration classes.  By default auto configuration is enabled. you need to opt in to enable that. it is possible by either adding the `@EnableAutoConfiguration` or `@SpringBootApplication` to one of the configuration class. 
To know what is enabled as auto configuration start the app by `--debug` switch. when application is started the it dumps all the information for matched and unmatched classes

you can always exclude by defining `@EnableAutoConfiguration(exclude={DataSourceAutoConfiguration.class})` on the  configuration class