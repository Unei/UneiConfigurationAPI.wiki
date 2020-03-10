# Locks / Access

Any configuration tree has a 'lock' system, calling ``IFlatConfiguration.lock()`` will prevent any further modifications to the configuration (includes saving and reloading).

You can check if a configuration has been locked using ``IFlatConfiguration.canAccess()`` (considers invalidation).

In some cases, a section (and all it's children) may be invalidated because it has been removed or the internal storage type has changed and is not compatible. In that case, a ``InvalidNodeException`` will be thrown when trying to get a child section out of this.

# Internal storage types

In case of non-flat configurations, because there are multiple types of "folder" (map and list) we have multiple types of way to manage those types.

You can find the type of a section by calling ``IConfiguration.getType()``.

You can also use ``IConfiguration.setType()`` but note that the behavior of this is undefined for non-empty sections.

As of now, we handle 3 types of storage:
* Map (key -> value)
* List (index -> value)
* Discontinued list (index -> value)

The discontinued list is a list with index that may not be following each other (ex: 1, 2, 6, 9) and removing an element does not move the others to fill the blank.

# File Representation

Within UneiConfiguration, we use our own path abstraction, known as ``SavedFile``.

A ``SavedFile`` is made of three components:
* The folder in which the file is located
* The name of the file (without extension)
* The extension of the file

You can directly use ``SavedFile`` if you want :
```java
// Using Java abstract pathname File :
new SavedFile(new File("./mySuperCoolFile.ext"));

// Or using all three components:
new SavedFile(null, "mySuperCoolFile", ".ext"); // null will be translated to 'new File(".")'
```

You can even get a 'virtual' file :
```java
new SavedFile();
```
This one does not represents any file on disk and any actions from Configurations to save/reload will succeed but without actually doing anything.

You can use those ``SavedFile`` instances when reading a configuration file by passing it instead of the folder and file name.

# NBT

In case you are using NBT format, know that a tiny library is included.

You can get the NBT representation of a configuration this way:
```java
INBTConfiguration myConfig = ...;
INBTTag nbt = myConfig.getTagCopy();
```
This will create a copy of the configuration, modifying the nbt **will not** apply to the configuration.

For a map configuration type, you will get a ``INBTCompound`` tag and for a list, you will get a ``INBTList`` tag.

To apply your changes:
```java
myConfig.setTagCopy(nbt);
```

# Updater

We provide an updater so that you can know if you ever are running with the last version of UneiConfiguration

To get the updater proceed like this:
```java
IUpdater uneiCfgUpdater = UneiConfiguration.getInstance().getUpdater();
```

Once you have it, you check our version whether synchronously or not:
```java
//sync :
uneiCfgUpdater.checkVersion();

// async:
uneiCfgUpdater.checkVersionAsync((updater, result) -> {});
```

# Plugins

If you are a Bukkit/Spigot/Whatever plugin, you can register your plugin's name so that we can have an idea of how many developers are using UneiConfiguration.

```java
UneiConfiguration.getInstance().registerMyNameInBStats("<YOUR PLUGIN NAME>");
```
Is all you have to do, we are using BStats to collect those data.

_**Just to be ok with everyone: You DO NOT have to register your name here, it is just for us to known if someone, somewhere is using it...**_