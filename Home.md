Welcome to the Hynick wiki!

With this Wiki page, you'll be able to understand how our plugin works, it's dependencies, and how to configure it correctly so you get the best experience possible. With this being said, grab a cup of coffee and let's get started!

Our plugin.yml looks like this:
```yml
name: Hynick
version: 1.0.0
main: net.pinger.hynick.HynickPlugin
api-version: 1.13
depend: [DisguiseAPI]
softdepend: [Vault, TAB]
```

With this mentioned you need to download [DisguiseAPI](https://www.spigotmc.org/resources/disguiseapi.103942/) for the plugin to start.
The later mentioned Vault and TAB are soft-dependencies for configuring player prefixes on both tab list and chat.
