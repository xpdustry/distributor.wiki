## Requirements

This plugin requires at least :

- Mindustry v146

- Java 17

- [SLF4MD](https://github.com/xpdustry/slf4md) v1+

## Development

Simply add the following in your build script to compile with distributor.

```groovy
repositories {
    maven("https://maven.xpdustry.com/releases")
}

dependencies {
    compileOnly("com.xpdustry:distributor-common-$MODULE:$VERSION")
}
```

Current modules are `api` and `permission-rank`.