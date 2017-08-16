## OSM

## maven
```
<dependency>
  <groupId>net.anwiba.spatial</groupId>
  <artifactId>anwiba-spatial-data-osm</artifactId>
  <version>1.0.52</version>
</dependency>
```

### Overpass

see [Overpass Json API](http://overpass-api.de/output_formats.html#json)
see [JSSD](https://github.com/AndreasWBartels/libraries/tree/master/spatial/core/data/Gis_Osm/src/main/schema/net/anwiba/spatial/osm/overpass/schema/v00_6)

#### usage
``` 
```

### Nominatim

see [description](http://geojson.org/geojson-spec.html)

see [JSSD](https://github.com/AndreasWBartels/libraries/tree/master/spatial/core/data/Gis_Osm/src/main/schema/net/anwiba/spatial/osm/nominatim/schema/v01_0)

#### usage
``` 
    String urlString = "http://nominatim.openstreetmap.org/search/where am i?format=jsonv2&addressdetails=1&limit=20&polygon_geojson=1";

    NominatimJsonObjectsUnmarshaller<Place> unmarshaller = new NominatimJsonObjectsUnmarshallerFactory()
        .create(Place.class);

    IHttpRequestExecutor httpRequestExecutor = new HttpRequestExcecutorFactory(
        new HttpClientConnectionManagerProvider()).create();
    ConvertingHttpRequestExecutor requestExecutor = new ConvertingHttpRequestExecutor(httpRequestExecutor);
    List<Place> places = requestExecutor.execute(
        canceler,
        () -> RequestBuilder.get(urlString).build(),
        (IResultProducer<List<Place>>) (
            inputStream,
            statusCode,
            statusMessage,
            contentType,
            contentEncoding) -> unmarshaller.unmarshal(inputStream));
```

---
