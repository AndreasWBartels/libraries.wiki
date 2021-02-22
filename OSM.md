## OSM

## maven
```
<dependency>
  <groupId>net.anwiba.spatial</groupId>
  <artifactId>anwiba-spatial-data-osm</artifactId>
  <version>1.1.121</version>
</dependency>
```

### Overpass

see [Overpass Json API](http://overpass-api.de/output_formats.html#json)

see [JSSD](https://github.com/AndreasWBartels/libraries/tree/master/spatial/core/data/Gis_Osm/src/main/schema/net/anwiba/spatial/osm/overpass/schema/v00_6)

#### usage
``` 
    String urlString = "http://overpass.osm.rambler.ru/cgi/interpreter?data=[out:json];rel(50.746,7.154,50.748,7.157);out;"

    OverpassJsonObjectsUnmarshaller<OverpassObject> unmarshaller = new OverpassJsonObjectsUnmarshaller()
        .create(OverpassObject.class);

    IHttpRequestExecutor httpRequestExecutor = new HttpRequestExcecutorFactory(
        new HttpClientConnectionManagerProvider()).create();
    ConvertingHttpRequestExecutor requestExecutor = new ConvertingHttpRequestExecutor(httpRequestExecutor);
    List<OverpassObject> objects = requestExecutor.execute(
        canceler,
        () -> RequestBuilder.get(urlString).build(),
        (IResultProducer<List<Place>>) (
            inputStream,
            statusCode,
            statusMessage,
            contentType,
            contentEncoding) -> unmarshaller.unmarshal(inputStream));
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
Dependencies for samples
```
<dependency>
  <groupId>net.anwiba.commons</groupId>
  <artifactId>anwiba-commons-http</artifactId>
  <version>1.0.58</version>
</dependency>
```
