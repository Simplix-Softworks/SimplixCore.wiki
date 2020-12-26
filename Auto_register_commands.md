# Auto register commands

### Dependencies
The extensions for the automatic command registration are located in platform-specific modules. The exact dependencies can be found below.
#### BungeeCord
```xml
<dependency>
    <groupId>dev.simplix</groupId>
    <artifactId>simplixcore-minecraft-bungeecord-dynamiccommands</artifactId>
    <version>1.0-SNAPSHOT</version>
    <scope>provided</scope>
</dependency>
```

#### Velocity
```xml
<dependency>
    <groupId>dev.simplix</groupId>
    <artifactId>simplixcore-minecraft-velocity-dynamiccommands</artifactId>
    <version>1.0-SNAPSHOT</version>
    <scope>provided</scope>
</dependency>
```

#### Spigot
```xml
<dependency>
    <groupId>dev.simplix</groupId>
    <artifactId>simplixcore-minecraft-spigot-dynamiccommands</artifactId>
    <version>1.0-SNAPSHOT</version>
    <scope>provided</scope>
</dependency>
```

You need to pass an instance of `DynamicCommandsSimplixModule` to the `register` method:
```java
SimplixInstaller
        .instance()
        .register(
            ExamplePlugin.class,
            new DynamicCommandsSimplixModule());
```
Now your command will be registered automatically, if it is a component which needs to be bound at `DynamicCommandsSimplixModule`. Example:
```java
import dev.simplix.core.common.aop.Component;
import dev.simplix.core.minecraft.bungeecord.dynamiccommands.DynamicCommandsSimplixModule;
import net.md_5.bungee.api.CommandSender;
import net.md_5.bungee.api.plugin.Command;

@Component(value = DynamicCommandsSimplixModule.class)
public class ExampleCommand extends Command {

  public ExampleCommand() {
    super("example");
  }

  @Override
  public void execute(CommandSender commandSender, String[] strings) {
    //
  }
}
```
