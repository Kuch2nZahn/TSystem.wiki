In order to save and read data, it is first necessary to initialize the file manager:

For Spigot/Paper:
```java
PaperFileManager fileManager = new PaperFileManager(this);
YamlConfiguration configuration = fileManager.getConfiguration();
```


For BungeeCord:
```java
BungeeFileManager bungeeFileManager = new BungeeFileManager(this);
Configuration configuration = bungeeFileManager.getConfiguration();
```