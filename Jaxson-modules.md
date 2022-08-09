The classpath of the application is scanned for Jaxson modules.
If one or more modules are found a configuration class is generated

```
@Configuration
public class JacksonConfiguration {

    @Bean
    @ConditionalOnMissingBean(JavaTimeModule.class)
    public JavaTimeModule javaTimeModule() {
        return new JavaTimeModule();
    }

    @Bean
    @ConditionalOnMissingBean(ParameterNamesModule.class)
    public ParameterNamesModule parameterNamesModule() {
        return new ParameterNamesModule();
    }

    @Bean
    @ConditionalOnMissingBean(Jdk8Module.class)
    public Jdk8Module jdk8Module() {
        return new Jdk8Module();
    }
}
```