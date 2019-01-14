## gpsd

[see GPSD-Projet](http://www.catb.org/gpsd/)

## maven
```
<dependency>
  <groupId>net.anwiba.spatial</groupId>
  <artifactId>anwiba-spatial-data-gpsd</artifactId>
  <version>1.0.180</version>
</dependency>
```

## usage

[see](https://github.com/AndreasWBartels/libraries/blob/master/spatial/core/data/Gis_Gpsd/src/main/java/net/anwiba/spatial/gps/gpsd/GpsdFacade.java)
``` 
  final GpsdFacade client = new GpsdFacade();

  try (Connection connection = client.connect()) {
    for (int i = 0; i < 30; i++) {
      final Poll poll = connection.poll();
      final Tpv[] tpvs = poll.getTpv();
      for (final Tpv tpv : tpvs) {
        final StringBuilder builder = new StringBuilder();
        builder.append("time: ");
        builder.append(tpv.getTime());
        builder.append(", device:");
        builder.append(tpv.getDevice());
        builder.append(", mode: ");
        builder.append(MessageFormat.format("{0,number,#0}", tpv.getMode()));
        builder.append(", latitude: ");
        builder.append(MessageFormat.format("{0,number,##0.0000000}", tpv.getLat()));
        builder.append(", longitude: ");
        builder.append(MessageFormat.format("{0,number,##0.0000000}", tpv.getLon()));
        builder.append(", altitude: ");
        builder.append(MessageFormat.format("{0,number,##0.000}", tpv.getAlt()));
        System.out.println(builder.toString());
      }
      Thread.sleep(500);
    }
  }

```

---
