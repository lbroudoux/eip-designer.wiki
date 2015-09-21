Generators are provided within features dedicated to specific generation target. For now, we have :
* [Apache Camel](http://camel.apache.org) support provided by the _EIP Designer extension for Apache Camel_ (`com.github.lbroudoux.dsl.eip.camel.feature` feature),
* [Spring Integration](http://projects.spring.io/spring-integration/) support provided by the _EIP Designer extension for Spring Integration_ (`com.github.lbroudoux.dsl.eip.spring.feature` feature)
* [JBoss SwitchYard](http://switchyard.jboss.org/) support provided by the _EIP Designer extension for Switchyard_ (`com.github.lbroudoux.dsl.eip.switchyard.feature` feature)

## Camel

### Launcher

### Switches and properties

| Property       | Description  | 
| ------------- | ------------- | 
| `camel.xml.generation_target` | Generation target for your Xml DSL routes. Pick a value from `BASE_SPRING` for the generic `camelContext` syntax, `BLUEPRINT` for the OSGi compliant syntax or `SWITCHYARD` when using Camel as an SCA/Switchyard implementation component. Default is `BASE_SPRING`
| `camel.java.package_name` | The Java package name where your Camel Java routes will be generated. Default is `com.example.mydomain.camel.routes`


## Spring Integration

### Launcher


## SwitchYard

### Launcher

### Switches and properties

| Property       | Description  |
| ------------- | ------------- |
| `switchyard.composite_name` | The name of the SCA composite to generate a descriptor for. Default is `switchyard-mydomain`
| `switchyard.composite_namespace` | The namespace of the SCA composite to generate a descriptor for. Do not forget versioning information! Default is `urn:com.example.switchyard:mydomain:1.0`
| `switchyard.component_impl` | Choose between `CAMEL_JAVA` for generating routes using Java DSL and `CAMEL_XML` for Xml DSL. Default is `CAMEL_XML`