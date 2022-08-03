# Schema location and package structure

Schemas must be located in the schemas directory relative to the main openapi file:  

/schemas/io/github/potjerodekool/api/model/User.yaml  
/openapi.yaml  

The directory structure in the schemas directory will be used to create packages for the models.

# Properties

| Name     | Info
| ---------| ----
| Required | If true then field will be final and set via constructor




# Patch models

In patch models the fields wil be of type JsonNullable.

```  
  import org.openapitools.jackson.nullable.JsonNullable;

  public class UserPatchRequestDto {

    private JsonNullable<String> name;

    public void setName(final String name) {
        this.name = JsonNullable.of(name);
    }
    
    public UserPatchRequestDto name(final String name) {
        this.name = JsonNullable.of(name);
        return this;
    }

    public JsonNullable<String> getName() {
        return this.name;
    }
}
```

