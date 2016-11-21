Data type inheritance definition 

### Definition

net/anwiba/json/schema/example/foo.jssd
```json
{
}
```

net/anwiba/json/schema/example/bar.jssd
```json
@JssdExtends(foo)
{
  "type": <java.lang.String> "Bar",
}
```
---
### result
net/anwiba/json/schema/example/Bar.java
```java
//Copyright (c) 2016 by Andreas W. Bartels
package net.anwiba.json.schema.example;

import com.fasterxml.jackson.annotation.JsonProperty;

public class Bar extends Foo {

    private String type = "Bar";

    @JsonProperty("type")
    public void setType(final String type) {
        this.type = type;
    }

    @JsonProperty("type")
    public String getType() {
        return this.type;
    }
}
```
---
