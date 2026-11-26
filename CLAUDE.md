# FlipsCommands

A library plugin that shades the CommandAPI once and initializes it. Every plugin that registers commands uses `commandapi-paper-shade` with `provided` scope (the parent pom manages it) and has `depend: [FlipsCommands]`.

- Never shade the CommandAPI into another plugin: the Paper classloaders share unrelocated classes between plugins, so a second copy leads to "onLoad() called more than once".
- FlipsLoader only initializes the CommandAPI when it is shaded into the plugin itself, so plugins using this one just register their commands.
