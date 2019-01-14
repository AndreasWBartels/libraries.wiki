## GeoJSON

see [GeoJSON](http://geojson.org/geojson-spec.html)
and [rfc7946](https://tools.ietf.org/html/rfc7946)

## maven
```
<dependency>
  <groupId>net.anwiba.spatial</groupId>
  <artifactId>anwiba-spatial-data-geo-json</artifactId>
  <version>1.0.180</version>
</dependency>
```

## usage
see tests for [read](https://github.com/AndreasWBartels/libraries/blob/master/spatial/core/data/Gis_Geo_Json/src/test/java/net/anwiba/spatial/geo/json/v01_0/GeoJsonV01_0UnmarshallerTest.java) and [write](https://github.com/AndreasWBartels/libraries/blob/master/spatial/core/data/Gis_Geo_Json/src/test/java/net/anwiba/spatial/geo/json/v01_0/GeoJsonV01_0MarshallerTest.java)

``` 
    final GeoJsonObjectUnmarshaller<Geometry> unmarshaller = this.factory.create(Geometry.class);
    Geometry geometry = unmarshaller.unmarshal("{\"type\" :\"Point\", \"coordinates\" :[100.0,0.0]}");
```

---
