This page explains how to import the Tiny Config library into your project.

## Gradle
First, you need to add the correct repository to your project.

### Groovy:
```groovy
repositories {
    maven { url = "https://nexus.dyonb.nl/repository/proton/" }
}
```

### Kotlin:
```kotlin
repositories {
    maven {
        setUrl("https://nexus.dyonb.nl/repository/proton/")
    }
}
```

Then, you need to add `tiny_config` as a dependency.

### Groovy:
```groovy
dependencies {
    implementation "io.github.protonmc:tiny_config:version"
}
```

### Kotlin:
```kotlin
dependencies {
    implementation("io.github.protonmc", "tiny_config", "version")
}
```

**Bonus**:
If you're making a Minecraft Fabric mod, you may want to `include` Tiny Config in your final mod jar file:
```groovy
dependencies {
    include "io.github.protonmc:tiny_config:version"
}
```

*Note: Remember to replace `version` with the actual latest version.*