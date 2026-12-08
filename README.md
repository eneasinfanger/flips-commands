# FlipsCommands

A library plugin for Paper that shades the [CommandAPI](https://commandapi.jorel.dev/) once and initializes it, so other plugins can register commands without bundling their own copy.

## Usage

Add the dependency to your plugin's `pom.xml`. The parent pom (`flips-pom`) manages the version and the `provided` scope:

```xml
<dependency>
    <groupId>dev.jorel</groupId>
    <artifactId>commandapi-paper-shade</artifactId>
</dependency>
```

Declare FlipsCommands in your `plugin.yml`:

```yaml
depend: [FlipsCommands]
```

Do not shade the CommandAPI into your own plugin.
