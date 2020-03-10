We consider two types of configurations :
* Flat and
* Non-flat

# Flat configurations
Flat configurations are those with only one depth of key-value entry.
For exemple:
```properties
key=value
```

In case path separators are used, they are considered part of a single key like:
```properties
key.subkey=value
```

### Flat formats are :
* Java Properties
* CSV
* FlatSQLite (more on this later)
* FlatMySQL (more on this later)

# Non-flat configuration
Non-flat configurations works like a file system, you have folders in which you may have other folders, files or nothing.
In that case, you can use path separators to navigate through the folders (Configuration sections) and eventually retrieve the files (Strings, Numbers, etc...).

There is one things that common file systems don't handle, lists. They are considered as simple file and content is not parsed if there are some sub-folders inside. We do. We handle lists, as they were simply named folders (name being the index in the list).

Example of a non-flat configuration:
```yaml
root:
    folder:
        file: 'Hello World!'
    another_file: 'Bonjour tout le monde !'
```

_Note that file separator are allowed in names, you can use escaping when specifying paths. But we do not recommend usage of those this way as it may lead to mistakes_

### Non-Flat formats are :
* YAML
* JSON
* Binary
* NBT
* SQLite (more on this later)
* MySQL (more on this later)