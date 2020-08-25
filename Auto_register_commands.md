### Dependencies

#### BungeeCord
```
<dependency>
    <groupId>dev.simplix</groupId>
    <artifactId>simplixcore-minecraft-bungeecord-dynamiccommands</artifactId>
    <version>1.0-SNAPSHOT</version>
 </dependency>
 <dependency>
    <groupId>dev.simplix</groupId>
    <artifactId>simplixcore-minecraft-bungeecord-dynamiclisteners</artifactId>
    <version>1.0-SNAPSHOT</version>
</dependency>
```

#### Spigot
```
<dependency>
    <groupId>dev.simplix</groupId>
    <artifactId>simplixcore-minecraft-spigot-dynamiccommands</artifactId>
    <version>1.0-SNAPSHOT</version>
 </dependency>
 <dependency>
    <groupId>dev.simplix</groupId>
    <artifactId>simplixcore-minecraft-spigot-dynamiclisteners</artifactId>
    <version>1.0-SNAPSHOT</version>
</dependency>
```

Adding to the required modules to the place you register your application as a SimplixApplication.
```java
SimplixInstaller
        .instance()
        .register(
            getClass(),
            new CommonSimplixModule(),
            new DynamicCommandsSimplixModule(this),
            new DynamicListenersSimplixModule(this));
```
Now your listener will be registered automatically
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
