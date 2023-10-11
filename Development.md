# Getting started

In your project, add the following lines in your `build.gradle[.kts]` :

<details>
<summary>Groovy</summary>
<br>

```gradle
repositories {
    maven { url = uri('https://maven.xpdustry.com/releases') }
}

dependencies {
    compileOnly 'fr.xpdustry:distributor-api:3.2.0'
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
    compileOnly("fr.xpdustry:distributor-api:3.2.0")
}
```

</details>

Then, add Distributor plugin name in your plugin dependencies in the `plugin.json` file :

```json
{
  "dependencies": [
    "distributor-core"
  ]
}
```

Now, reload your project and you should be able to use the Distributor API.

# Features

TODO

