# Dynamic Library Loader
WIP

### Benefits over shading

Due to file size constraints on plugin hosting services like SpigotMC, some plugins with shaded dependencies might eventually become too large to upload.
This is especially important for premium resources that require to be hosted on SpigotMC directly and not via a link to a GitHub release.

Also, shading usually requires you to relocate your dependencies - If you forget to do so your plugin might clash with other ones.

### Depending on artifacts.
You can easily depend on artifacts by adding a dependencies.json file to your .jar file. Those dependencies will be loaded while your application gets installed as a SimplixApplication ([See getting started for more information](https://github.com/Simplix-Softworks/SimplixCore/wiki/Getting-started)). 

### Depending on plugins.
