# Introduction

Welcome to the Distributor wiki!

This wiki covers the basics you need to know to write your plugins using the Distributor API.

If you think some important bits of information are missing, tell us about it in the [Xpdustry discord server](https://discord.xpdustry.fr) in the #support channel.

# Getting started

If you haven't created your project yet, use [Xpdustry/TemplatePlugin](https://github.com/Xpdustry/TemplatePlugin) as template.

If you already have a project, make sure you use the [shadow gradle plugin](https://imperceptiblethoughts.com/shadow/) to bundle your plugin and not doing it directly in the `jar` task such as

```gradle
task jar {
    from {
        configurations.runtimeClasspath.collect { it.isDirectory() ? it : zipTree(it) }
    }
}
```

Once you checked your project, let's grab the Distributor API by adding the following

```gradle
repositories {
    maven { url = uri('https://maven.xpdustry.fr/releases') }
}

dependencies {
    compileOnly 'fr.xpdustry:distributor-api:3.0.0-rc.2'
}
```

Finally, add Distributor plugin name in your plugin dependencies in the `plugin.json` file.

```json
{
  "dependencies": [
    "xpdustry-distributor-core"
  ]
}
```

Now, reload your project and you should be able to use the Distributor API.

For specific
