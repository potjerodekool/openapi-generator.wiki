# Maven

Add the plugin to the build section in your pom and specify were your openapi file is located and in which package the configuration file (with io.swagger.v3.oas.models.OpenAPI bean) must be generated:

```
<build>
  <plugins>
    ...
    <plugin>
      <groupId>io.github.potjerodekool</groupId>
      <artifactId>open-api-maven-plugin</artifactId>
      <version>1.0-SNAPSHOT</version>
      <executions>
        <execution>
          <goals>
            <goal>generate</goal>
          </goals>
          <configuration>
            <openApiFile>openapi/spec.yaml</openApiFile>
            <configPackageName>com.github.potjerodekool.demo.config</configPackageName>
          </configuration>
        </execution>
      </executions>
    </plugin>
  </plugins>
</build>
```

The open api file should only contain things like info and servers. The paths must be specified in one or more separate yaml files just like the schemas.