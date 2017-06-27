
So to sum up, when packaging the application build the name is taken from the IDE Standalone Settings as follows:

* Windows, MacOS, Linux: The executable/bundle name is from __General > Standalone Name__.

* iOS: The name displayed under the application icon on the device is from __iOS > Display Name__.

* Android: The name displayed under the application icon on the device is from __Android > Label__.

The `name` setting in `app.yml` is not used in packaging the application build. It is an optional setting that does  not override any of the IDE Standalone Settings. You might use it to define a name you will use in your application's About section (retrieving it with `levureAppGet`). You might also think of it as a title or heading for the `app.yml`.

There are only two cases where settings in the `app.yml` override the IDE Standalone Settings:

1. The `version` and `build` numbers should override standalone settings on all platforms. This allows you to update version and build in one place (the `app.yml`) instead of having to go into standalone settings and update each platform.

   Right now Levure is not updating `version` and `build` on iOS and Android. However that will change soon.  

2. The `copy files` settings in `app.yml` override __Copy Files__ in IDE Standalone Settings. You should not use the __Copy Files__ pane at all, the only panes used in the IDE settings are __General__, __Inclusions__, and the platforms.

Is this correct?
