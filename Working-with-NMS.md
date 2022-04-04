In order to use MultiPaper NMS you will first need to clone a copy locally then perform the following commands

```
./gradlew applypatches && ./gradlew publishToMavenLocal
```

After you have done that you need to add it into your project.

You will need to run BuildTools in order to compile the NMS.
```
java -jar BuildTools.jar --rev 1.18.1 --remapped
```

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

```
<plugin>
    <groupId>net.md-5</groupId>
    <artifactId>specialsource-maven-plugin</artifactId>
    <version>1.2.2</version>
    <executions>
        <execution>
            <phase>package</phase>
            <goals>
                <goal>remap</goal>
            </goals>
            <id>remap-obf</id>
            <configuration>
                <srgIn>org.spigotmc:minecraft-server:1.18.1-R0.1-SNAPSHOT:txt:maps-mojang</srgIn>
                <reverse>true</reverse>
                <remappedDependencies>org.spigotmc:spigot:1.18.1-R0.1-SNAPSHOT:jar:remapped-mojang</remappedDependencies>
                <remappedArtifactAttached>true</remappedArtifactAttached>
                <remappedClassifierName>remapped-obf</remappedClassifierName>
            </configuration>
        </execution>
        <execution>
            <phase>package</phase>
            <goals>
                <goal>remap</goal>
            </goals>
            <id>remap-spigot</id>
            <configuration>
                <inputFile>${project.build.directory}/${project.artifactId}-1.18.1-R0.1-SNAPSHOT-remapped-obf.jar</inputFile>
                <srgIn>org.spigotmc:minecraft-server:1.18.1-R0.1-SNAPSHOT:csrg:maps-spigot</srgIn>
                <remappedDependencies>org.spigotmc:spigot:1.18.1-R0.1-SNAPSHOT:jar:remapped-obf</remappedDependencies>
            </configuration>
        </execution>
    </executions>
</plugin>
```