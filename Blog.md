# Configuring your Enterprise Java Microservice

An important part of a microservice is the need to properly configure it when deployed. Different deployment scenarios will need different configurations. Most applications need to be configured based on a running environment. So it must be possible to modify configuration information from outside of the application so that the application itself does not need to be repackaged. So when writing your microservice, you need a reliable, simple, and standard way to get the configuration into your implementation at runtime.

As part of the work in the [Eclipse MicroProfile](http://microprofile.io) project, a specification was developed to define a standard way to get your configuration information in your microservice implementation. This is the [MicroProfile Config specification](http://microprofile.io/project/eclipse/microprofile-config) introduced in [MicroProfile 1.1](https://github.com/eclipse/microprofile-bom/releases/download/1.1.0/microprofile-spec.pdf).

The MicroProfile Config specification is based upon the Contexts and Dependency Injection (CDI) specification and supports using dependency injection to inject configuration information into your microservice implementation.

## Sources of Configuration Information

Configuration information for your microservice can come from different locations and come in different formats. For example, system properties and environment variables are commonly used as are properties files or resources, XML files or resources, and even data sources such as a database. In the MicroProfile Config specification, these sources of configuration data are called ConfigSources. All implementations of MicroProfile Config, such as the implementation included in [Open Liberty](https://openliberty.io/), support the required ConfigSources of the system properties, the environment variables, and the properties resource `META-INF/microprofile-config.properties` found on the classpath of the microservice implementation.

Since the same configuration property could be defined in multiple ConfigSources, a prioritization can be used to determine which ConfigSource is used for the configuration property value. The default prioritization has system properties before environment variables before the properties resource `META-INF/microprofile-config.properties`. This means you can supply some default configuration in the properties resource `META-INF/microprofile-config.properties` packages with your microservice implementation. Then the system properties and environment variables can be used to replace some or all of the configuration with more specific configuration for the current deployment of your microservice implementation.

Sometimes configuration information can change dynamically. Microservice implementations need to be able to access the latest configuration information without the need to be restarted. This is particularly important for microservices running in a cloud environment. MicroProfile Config supports configuration information that can be dynamically updated.

## Type Safety of Configuration Information

While ConfigSources supply configuration values as Strings, your microservice implementation will often need your configuration information in data types other than String. The MicroProfile Config specification supports Converters which convert String values to many standard Java types including all the primitives and their wrapper types, a number of time-based types and URL.

Your microservice implementation can also provide custom Converters to handle conversion to any types not already covered by the required Converters.

***

So go ahead and checkout MicroProfile Config as a convenient way to handle configuration duties for your Java microservice implementation! And if you have ideas on enhancements to MicroProfile Config, then get involved with the Eclipse MicroProfile community and suggest them.

***

### References

* [Eclipse MicroProfile](http://microprofile.io)
* [MicroProfile Config 1.1 specification](https://github.com/eclipse/microprofile-config/releases/download/1.1/microprofile-config-spec.pdf)
* [Eclipse MicroProfile specifications](https://github.com/eclipse/microprofile-bom/releases)