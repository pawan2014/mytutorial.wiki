# Spring Log
Spring Use Logback. to display more debug information from the jar files added to your project. 
add this switch  --debug while running the appliction jar.

To write to the file define logging.file or logging.path in application.properties. by default will rotate pr 10MB
ERROR, WARN and INFO are logged by default

Log LEVEL can be configured per package
`
logging.level.root=WARN
logging.level.org.springframework.web=DEBUG
`
**Custom Log configuration**
for any custom logging framework, the file can be added to configure the logging framework. for e.g. logback-spring.xml. this file can be placed in the root of the classpath, or in a location specified by the Spring Environment property logging.config.


