# Getting started

First, you'll need to add the Xpdustry maven repository and the Distributor API to your build script :

<details>
<summary>Groovy</summary>
<br>

```gradle
repositories {
    maven { url = uri('https://maven.xpdustry.com/releases') }
}

dependencies {
    compileOnly 'com.xpdustry:distributor-common-api:4.0.0'
}
```

</details>

<details>
<summary>Kotlin</summary>
<br>

```gradle.kts
repositories {
    maven("https://maven.xpdustry.com/releases")
}

dependencies {
    compileOnly("com.xpdustry:distributor-common-api:4.0.0")
}
```

</details>

Then, add Distributor API name in your plugin dependencies in the `plugin.json` file :

```json
{
  "dependencies": [ "distributor-common" ]
}
```

Now, reload your project and you should be able to use the Distributor API.
