Welcome to the Distributor wiki!

This wiki covers the basics you need to know to write your plugins using the Distributor API.

# Getting started

# Adding Distributor

> If you haven't created your plugin yet, I recommend using [Xpdustry/TemplatePlugin](https://github.com/Xpdustry/TemplatePlugin) as template.

First, get the distributor jar from our maven repository by adding the following lines in your `build.gradke[.kts]`.

```gradle
repositories {
    maven { url = uri("https://maven.xpdustry.fr/releases") }
}

dependencies {
    compileOnly("fr.xpdustry:distributor-api:3.0.0")
}
```

Then, add distributor as a plugin dependency in your `plugin.json` file

```json
{
  "dependencies": [
    "xpdustry-distributor-core"
  ]
}
```

Now, reload your project and you should be able to use the Distributor API.

