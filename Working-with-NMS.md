In order to use MultiPaper NMS you will first need to clone a copy locally then perform the following commands

```
./gradlew applypatches && ./gradlew publishToMavenLocal
```

After you have done that you need to add it into your project.

Maven:
```
<dependency>
    <groupId>puregero.multipaper</groupId>
    <artifactId>MultiPaper-Server</artifactId>
    <version>1.18.1-R0.1-SNAPSHOT</version>
    <classifier>mojang-mapped</classifier>
    <scope>provided</scope>
</dependency>
```