As explained [here](https://github.com/Unei/UneiConfigurationAPI/wiki/How-Configuration-Works), there are two types of configurations, flat and non-flat.

Within UneiConfiguration, a non-flat configuration is nothing but an extension of a flat one, as such even a section can be considered a flat configuration in which path separators *actually* works as if you were using a non-flat.

Here is some of the type hierarchy in UneiConfiguration :
```
IFlatConfiguration
  ├─ IFlatCSVConfiguration
  ├─ IFlatPropertiesConfiguration
  ├─ ...
  └─ IConfiguration (non-flat)
       ├─ IYAMLConfiguration
       ├─ INBTConfiguration
       └─ ...
```
There are more interfaces that can serve yours needs, if want to know more about them, you can check the Javadoc.

# Navigation and path symbols

For the non-flat configurations, we made our file system. Each section is a `NavigableFile` with parent and children, located at a precise path.

We handle two types of path symbols:

Bukkit type, using dots ('`.`') like:
> first.second.third..third[4].fifth

and Unix type, using slashes ('`/`') like (same path):
> first/second/third/../third[4]/fifth

Available symbols are

| Type | Bukkit | Unix |
|---|---|---|
| Root | `.` | `/` |
| Separator | `.` | `/` |
| Index | `[<index>]` | `[<index>]` |
| Parent | `..` | `..` |

_Note: In Bukkit ``a..b`` use **one** parent whereas if you add path separators (``a....b``) it became **two** parents._

_In Unix, ``a/../b`` use only one parent as it should._

_**Unless you change it, the default path symbols used are of Bukkit-type.**_

_**Auto Detection of path symbols type is not supported and won't be (it cannot be done safely)**_