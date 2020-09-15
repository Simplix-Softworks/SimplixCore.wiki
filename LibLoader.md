# Dynamic Library Loader
WIP

### Benefits over shading

Due to file size constraints on plugin hosting services like SpigotMC, some plugins with shaded dependencies might eventually become too large to upload.
This is especially important for premium resources that require to be hosted on SpigotMC directly and not via a link to a GitHub release.

Also, shading usually requires you to relocate your dependencies - If you forget to do so your plugin might clash with other ones.

### Depending on artifacts.
You can easily depend on artifacts by adding a dependencies.json file to your .jar file. Those dependencies will be loaded while your application gets installed as a SimplixApplication ([See getting started for more information](https://github.com/Simplix-Softworks/SimplixCore/wiki/Getting-started)).

Let's illustrate the usage of the dependency manager with a real-world example.
We want to make use of the coroutines that Kotlin provides. The .jar file can be quite big and we plan to reuse it with different plugins so it is wiser to use it as a shared library instead of shading it.

```xml
 <dependency>
   <groupId>org.jetbrains.kotlinx</groupId>
   <artifactId>kotlinx-coroutines-core</artifactId>
   <version>1.2.1</version>
  <scope>provided</scope> <!-- Must be provided now -->
</dependency>
```

How would our dependencies.json look like now?

```
{
  "repositories": [
    {
      "id": "central",
      "url": "https://repo1.maven.org/maven2/"
    },
    {
      "id": "jcenter",
      "url": "http://jcenter.bintray.com"
    }
  ],
  "dependencies": [
    {
      "groupId": "org.jetbrains.kotlinx",
      "artifactId": "kotlinx-coroutines-core",
      "version": "1.3.9"
    }
  ]
}
```


### Depending on plugins.
