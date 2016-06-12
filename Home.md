# Spring Notes

## Impotant  annotation
@Configuration
@EnableAutoConfiguration
@ComponentScan

* above 3 can also be replaced with `@SpringBootApplication`
* Main application class should be in a root package above other classes.it implicitly defines a base “search package” for certain items

You don't need all the configuration in one class. The `@Import` annotation can be used to import additional configuration classes.  By default auto configuration is enabled. you need to opt in to enable that. it is possible by either adding the `@EnableAutoConfiguration` or `@SpringBootApplication` to one of the configuration class. 
To know what is enabled as auto configuration start the app by `--debug` switch. when application is started the it dumps all the information for matched and unmatched classes

you can always exclude by defining `@EnableAutoConfiguration(exclude={DataSourceAutoConfiguration.class})` on the  configuration class. you can also use the `spring.autoconfigure.exclude` in the application.properties file

`@ComponentScan` is used to scan the packages. `@Autowired` is the constructor approach to inject objects. if application class is at root the there is no need to add property to @componentscan. 

## Running application in debug mode
`java -Xdebug -Xrunjdwp:server=y,transport=dt_socket,address=8000,suspend=n -jar target/myproject-0.0.1-SNAPSHOT.jar`

When running application with gradle the you can also export the variables that can be consumed by running code
export JAVA_OPTS=-Xmx1024m -XX:MaxPermSize=128M -Djava.security.egd=file:/dev/./urandom

Cache options are usually configured by settings in your application.properties file. For example, Thymeleaf offers the spring.thymeleaf.cache property.

Applications that use spring-boot-devtools will automatically restart whenever files on the classpath change.
**Disabling restart** you can disable it using the spring.devtools.restart.enabled property. If you need to completely disable restart support `System.setProperty("spring.devtools.restart.enabled", "false");`

Using a **trigger** file : `spring.devtools.restart.trigger-file` which is a special file that must be modified when you want to actually trigger a restart check

## Global Setting
ou can configure global devtools settings by adding a file named `.spring-boot-devtools.properties` to your $HOME folder. Any properties added to this file will apply to all Spring Boot applications on your machine that use devtools.

##Application events and listeners
> Need to understand more

## Unit Test
It is often desirable to call setWebEnvironment(false) when using SpringApplication within a JUnit test.

## External Configuration
Property values can be injected directly into your beans using the @Value annotation.
`@Value("${name}")
 private String name;`

There are different ways to configure the vlaues
* Command line arguments 
* SPRING_APPLICATION_JSON like $ SPRING_APPLICATION_JSON='{"foo":{"bar":"spam"}}'
* Java System properties -Dspring.application.json='{"foo":"bar"}'
* application.properties inside the jar file and then outside the jar
* or at @Configuration level

### Random values
RandomValuePropertySource inject random values  
`my.secret=${random.value | int | long}    
my.number.less.than.ten=${random.int(10)}    
my.number.in.range=${random.int[1024,65536]}  `

### application.properties
properties from the file are added to the *Environment*. Will load files from 
* /config
* /
* classpath root

SPRING_CONFIG_NAME is same as spring.config.name in case of environment variables. Profile-specific properties can also be defined using the naming convention `application-{profile}.properties`. Profile-specific files always overriding the non-specific ones irrespective of whether the profile-specific files are inside or outside your packaged jar. 
Environment has default Profile.  if no profiles are explicitly activated then properties from `application-default.properties` are loaded

**Placeholders** in properties : 
    `app.name=MyApp  
    app.description=${app.name} is a Spring Boot application`

**Accessing list properties**
my.servers[0]=dev.bar.com
my.servers[1]=foo.bar.com

add at class or method level @ConfigurationProperties(prefix="my") and add following
`    private List<String> servers = new ArrayList<String>();  
    public List<String> getServers() {
        return this.**servers**;
    }
`