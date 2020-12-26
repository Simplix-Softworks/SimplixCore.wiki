# Auto register listeners

### Dependencies required
The extensions for the automatic listener registration are located in platform-specific modules. The exact dependencies can be found below.
#### BungeeCord
```xml
<dependency>
    <groupId>dev.simplix.core</groupId>
    <artifactId>simplixcore-minecraft-bungeecord-dynamiclisteners</artifactId>
    <version>1.0-SNAPSHOT</version>
    <scope>provided</scope>
</dependency>
```

#### Velocity
```xml
<dependency>
    <groupId>dev.simplix.core</groupId>
    <artifactId>simplixcore-minecraft-velocity-dynamiclisteners</artifactId>
    <version>1.0-SNAPSHOT</version>
    <scope>provided</scope>
</dependency>
```

#### Spigot
```xml
<dependency>
    <groupId>dev.simplix.core</groupId>
    <artifactId>simplixcore-minecraft-spigot-dynamiclisteners</artifactId>
    <version>1.0-SNAPSHOT</version>
    <scope>provided</scope>
</dependency>
```

Adding to the required modules to the place you register your application as a SimplixApplication.
```java
SimplixInstaller
        .instance()
        .register(
            ExamplePlugin.class
            new DynamicListenersSimplixModule(this));
```
Now your listener will be registered automatically
```java
import dev.simplix.core.common.aop.Component;
import dev.simplix.core.minecraft.bungeecord.dynamiclisteners.DynamicListenersSimplixModule;
import net.md_5.bungee.api.event.ChatEvent;
import net.md_5.bungee.api.plugin.Listener;
import net.md_5.bungee.event.EventHandler;

@Component(DynamicListenersSimplixModule.class)
public class ExampleListener implements Listener {

  @EventHandler
  public void chat(@NonNull ChatEvent chatEvent) {

  }
}
```
