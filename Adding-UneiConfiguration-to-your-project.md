## Maven

If you're using Maven, simply add this to the `dependencies` section of your POM.

```xml
<repositories>
    <repository>
        <id>unei-repo</id>
        <name>Unei</name>
        <url>http://unei.gitlab.io/maven</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>me.unei</groupId>
        <artifactId>uneiconfiguration-api</artifactId>
        <version>1.2</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

## Gradle

If you're using Gradle, you need to add these lines to your build script.

```gradle
repositories {
    mavenCentral()
}

dependencies {
    compile 'me.lucko.luckperms:luckperms-api:4.4'
}
```
> Note: `compile` can be optionally replaced by either `api` or `implementation` on newer Gradle versions to distinguish whether dependant projects should transitively pick up the LuckPerms API dependency.