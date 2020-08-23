The ListenerAPI is located in simplixcore-common-api. Specific Events for Minecraft are found in the simplixcore-minecraft-api module.

![#1](https://i.imgur.com/CiYTGob.png)
![#2](https://i.imgur.com/JkNeeRE.png)

```
 <repository>
  <id>SimplixPublic</id>
  <url>https://repo.simplix.dev/repository/simplixsoft-public/</url>
</repository>
```

### Dependencies:

```
 <repository>
  <id>simplixsoft-public</id>
  <url>https://repo.simplix.dev/repository/simplixsoft-public/</url>
</repository>
```

```
<dependency>
  <groupId>dev.simplix</groupId>
  <artifactId>simplixcore-common-api</artifactId>
  <version>1.0.0-SNAPSHOT</version>
</dependency>
```

```
<dependency>
  <groupId>dev.simplix</groupId>
  <artifactId>simplixcore-minecraft-api</artifactId>
  <version>1.0.0-SNAPSHOT</version>
</dependency>
```

### Basic structure
The SimplixPlattform makes use of its own Event & Listener system. It is needed for our own standalone applications as well as for our plugins. It also contains some abstracted and therefore platform independent events from Spigot/BungeeCord. The SimplixCore handles calling these events on the given platform. You can just start Listening for the given events from the simplixcore-minecraft-api module.

### Creating listeners
Hello world listener:
![](https://i.imgur.com/DzKIDRB.png)

![Standard methods in an event](https://i.imgur.com/iRzY1mt.jpg)

Listening for a ChatEvent in a platform-independent way.
![](https://i.imgur.com/XibCm2R.jpg)

Real-world example: ChatBlocker
![](https://i.imgur.com/9r3RTFF.png)

#### [Auto register listeners](https://github.com/Simplix-Softworks/SimplixCore/wiki/Auto_register_listeners)

### Creating own events
![](https://i.imgur.com/10tNDHK.png)
### Calling own events
![](https://i.imgur.com/36kcnlr.png)



