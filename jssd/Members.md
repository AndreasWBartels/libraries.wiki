### Definition
net/anwiba/json/schema/example/bar.jssd
```json
{
  "member": <string> null
}
```
---
### result
net/anwiba/json/schema/exampleBar.java
```java
//Copyright (c) 2016 by Andreas W. Bartels
package net.anwiba.json.schema.example;

import com.fasterxml.jackson.annotation.JsonProperty;

public class Bar {

    private String member = null;

    @JsonProperty("member")
    public void setMember(final String member) {
        this.member = member;
    }

    @JsonProperty("member")
    public String getMember() {
        return this.member;
    }

}
```
---
