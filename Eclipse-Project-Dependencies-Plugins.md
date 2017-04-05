The eclipse project dependencies plugin, use the eclipse workspace model to visualize project dependencies.

![Plugin view](https://github.com/AndreasWBartels/libraries/wiki/plugins/project-dependencies-plugin.png)

### Features

### Install

[Download plugins](https://github.com/AndreasWBartels/libraries/wiki/plugins/anwiba-eclipse-distribution-1.0.24-distribution.zip)

copy the following folders into your eclipse plugins folder

plugins/net.anwiba.eclipse.project.dependencies-1.0.24
plugins/net.anwiba.eclipse.libraries-1.0.24
plugins/net.anwiba.eclipse.commons-1.0.24

add the following line to eclipse.ini file

```
-Dnet.anwiba.eclipse.project.dependency.yed.jar={yed home path}/yed.jar
```

Open plugin view:

Window -> Show View -> Others...

![show view](https://github.com/AndreasWBartels/libraries/wiki/plugins/project-dependencies-plugin-show-view.png)

choose ANWIBA Java Tools -> Project Dependencies


---