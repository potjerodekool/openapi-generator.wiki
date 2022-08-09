Multiple openapi files are used to descripe an api. There is a main api file which may contain things like info, servers, security.
The paths and schemas are placed in separate files.

```openapi: "3.0.0"
info:
  version: 1.0.0
  title: Swagger Petstore
  license:
    name: MIT
servers:
  - url: http://petstore.swagger.io/v1
components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
security:
  - bearerAuth: []
```

Based on the main openapi file an configuration class is generated

```
@Configuration
public class OpenApiConfiguration {

    @Bean
    public OpenAPI api() {
        return new OpenAPI().info(new Info()
                     .title("Swagger Petstore")
                     .version("1.0.0")
                     .license(new License()
                       .name("MIT"))
                       .contact(new Contact()
                         .extensions(Map.ofEntries())))
                     .components(new Components()
                       .addSecuritySchemes("bearerAuth", 
                         new SecurityScheme()
                           .name("bearerAuth")
                           .type(Type.HTTP)
                           .scheme("bearer")
                           .bearerFormat("JWT")))
                     .addSecurityItem(new SecurityRequirement().addList("bearerAuth"));
    }
}
```