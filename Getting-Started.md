Getting started with the Pwing Races API is fairly simple. Pwing Races on its own shades this API in with the plugin, so just adding it to your build path or dependencies will work.

## Maven:

Add the repository:
```xml
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
```

Add the dependency:
```xml
    <dependency>
        <groupId>com.github.Pwing-Minecraft</groupId>
        <artifactId>PwingRaces-API</artifactId>
        <version>-SNAPSHOT</version>
        <scope>provided</scope>
    </dependency>
```

## Gradle:

Add the repository:
```gradle
allprojects {
  repositories {
    ...
    maven { url 'https://jitpack.io' }
  }
}
```

Add the dependency:
```gradle
  dependencies {
    implementation 'com.github.Pwing-Minecraft:PwingRaces-API:Tag'
  }
```

## Other
If you're not using either of these tools and are just using a normal build path manager, like that in Eclipse, you must either compile the jar on your own, download it from one of the repository links above directly, or have purchased the Pwing Races plugin and added the jar to your build path.

Now that you have the API added to your build path, you can now start coding with it!