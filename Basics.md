# Basics
### Library
The libraries that get dynamically loaded from the SimplixCore for a given SimplixApplication are .jar files contained in the ./libraries folder.

![Library](https://i.imgur.com/yuc70Yn.png)  

### SimplixLibrary
A SimplixLibrary is a library that is loaded as a SimplixApplication and therefore will be capable of using the dependency injection possibilities the SimplixCore brings. Also, normal applications can specify SimplixLibrary that needs to be loaded before the application starts up. SimplixLibraries are also capable of depending on each other.