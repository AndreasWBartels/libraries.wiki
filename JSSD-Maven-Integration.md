```xml

      <plugin>
        <groupId>net.anwiba.commons.tools</groupId>
        <artifactId>anwiba-tools-definition-schema-json</artifactId>
        <version>1.1.121</version>
        <executions>
          <execution>
            <id>generate</id>
            <phase>generate-sources</phase>
            <goals>
              <goal>generate</goal>
            </goals>
            <configuration>
              <pakkage>net.anwiba.commons.json.schema.v1_0</pakkage>
              <comment>Copyright (c) 2016 by Andreas W. Bartels</comment>
              <addJSSDFilesToCompileSourceRoot>true</addJSSDFilesToCompileSourceRoot>
            </configuration>
          </execution>
        </executions>
      </plugin>
```
Complete Example: [see](https://github.com/AndreasWBartels/libraries/blob/master/commons/advanced/Commons_Json/pom.xml)


Dependencies: [see](https://mvnrepository.com/artifact/net.anwiba.commons.tools/anwiba-tools-definition-schema-json)
