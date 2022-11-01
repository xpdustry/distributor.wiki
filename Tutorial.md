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

Then, add Distributor plugin name in your plugin dependencies in the `plugin.json` file.

```json
{
  "dependencies": [
    "xpdustry-distributor-core"
  ]
}
```

Now, reload your project and you should be able to use the Distributor API.

# The main class

Distributor provides a better `Plugin` class called `ExtendedPlugin`. It comes with :

- A slf4j logger (accessible with `getLogger()`).

- A descriptor (the plugin information from `plugin.json` accessible with `getDescriptor()`).

- A directory (using a `Path` object, the directory is guaranteed to be created at the plugin creation, accessible with `getDirectory()`).


It also fixes a quirk of `Plugin` where `registerServerCommands` is called before `init`.

To make it possible, `ExtendedPlugin` redirects the standard plugin methods to new ones :

- `init` -> `onInit` (is guaranteed to be called first after the plugin instantiation).

- `registerServerCommands` -> `onServerCommandsRegistration` (is called after `onInit`).

- `registerClientCommands` -> `onClientCommandsRegistration` (is called after `onServerCommandsRegistration`).


There is also an additional method called `onExit` that is called right before the server closes.

> There is also `onLoad` called on ServerLoadEvent but it's useless, will be removed in the final release.

# Commands

An implementation of [Cloud](https://github.com/Incendo/cloud) command framework for Mindustry is availabe in Distributor. Take a quick look at their [documentation](https://github.com/Incendo/cloud/blob/master/docs/README.adoc) and come back here.

Here is an example plugin taking advantage of cloud features :

```java
import arc.util.CommandHandler;
import cloud.commandframework.ArgumentDescription;
import cloud.commandframework.arguments.standard.StringArgument;
import cloud.commandframework.meta.CommandMeta;
import fr.xpdustry.distributor.api.command.ArcCommandManager;
import fr.xpdustry.distributor.api.command.argument.PlayerArgument;
import fr.xpdustry.distributor.api.command.sender.CommandSender;
import fr.xpdustry.distributor.api.plugin.ExtendedPlugin;
import mindustry.gen.Groups;
import mindustry.gen.Player;

public final class ExamplePlugin extends ExtendedPlugin {

    private final ArcCommandManager<CommandSender> serverCommands = ArcCommandManager.standard(this);
    private final ArcCommandManager<CommandSender> clientCommands = ArcCommandManager.standard(this);

    @Override
    public void onServerCommandsRegistration(final CommandHandler handler) {
        this.serverCommands.initialize(handler);
        this.serverCommands.command(this.serverCommands.commandBuilder("count-players")
                .meta(CommandMeta.DESCRIPTION, "Display the number of online players.")
                .handler(ctx -> {
                    // Here, sendMessage will internally call Log.info
                    ctx.getSender().sendMessage("There are currently " + Groups.player.size() + " players.");
                }));
        this.onSharedCommandsRegistration(this.serverCommands);
    }

    @Override
    public void onClientCommandsRegistration(final CommandHandler handler) {
        this.clientCommands.initialize(handler);
        this.clientCommands.command(this.clientCommands.commandBuilder("whisper")
                .meta(CommandMeta.DESCRIPTION, "Send a private message to another player.")
                .argument(PlayerArgument.of("player"), ArgumentDescription.of("The receiver of the message."))
                .argument(StringArgument.greedy("message"))
                .handler(ctx -> {
                    final var string = String.format(
                            "%s sent you this message: %s",
                            ctx.getSender().getPlayer().plainName(),
                            ctx.get("message") // No need to cast the argument here
                    );
                    // Here, sendMessage will internally call player.sendMessage
                    ctx.<Player>get("player").sendMessage(string);
                }));
        this.onSharedCommandsRegistration(this.clientCommands);
    }
    
    // This trick allows you to create commands regardless of the user thanks to the sender neutral class CommandSender
    private void onSharedCommandsRegistration(final ArcCommandManager<CommandSender> manager) {
        manager.command(manager.commandBuilder("echo")
                .meta(CommandMeta.DESCRIPTION, "Echo something.")
                .argument(StringArgument.greedy("text"), ArgumentDescription.of("The text to echo."))
                .handler(ctx -> {
                    ctx.getSender().sendMessage(">>> " + ctx.get("text"));
                }));
    }
}
```

> As you can see, the command managers need to be initialized with it's target `CommandHandler`, not doing this will throw an exception on command registration.
