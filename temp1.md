
Jim,

Here are some answers to your questions:

_Why there can be a user folder but not a shared one for Android?_

On Android, apps are isolated and sandboxed similar to iOS so there are no shared folders like you have in macOS and Windows.

_Does the folder & prefs file persist when the app closes?_

Yes. Regarding preferences, Levure automatically saves the preferences file right before shutdown. Levure does not automatically save preferences whenever you set or change a preference, it only saves before shutdown. You can force preferences to be saved at any time using [prefsSave](https://github.com/trevordevore/levure/wiki/helper-preferences#prefsSave).

_levureApplicationDataFolder() returned /data/user/0/org.uom.adft/files/Application Support/adfu1 where org.uom.adft was the app bundle name & adfu was the application data folder I specified in app.yml. Is that an alias to the path you mentioned above?_

Yes. On Android, Levure uses the LiveCode function `specialFolderPath("documents")` to get the path to the Documents folder for your app. In your case, `specialFolderPath("documents")` should return something like `/data/user/0/org.uom.adft/files` but you do not need to know the gory path details other than to satisfy your curiosity.

In practice, you will use `specialFolderPath("documents")` to get the path to the Documents folder which is where your app is able to write and store folders and files on Android. And you will use `levureApplicationDataFolder()` to get the path to your application data folder within the Documents folder. Again, you do not need to know the path details, you simply trust that those functions return the correct path and then append your specific file and folder names onto that path.

_I've tested this and verified that preferences are saved between app sessions. I'd still like to find the folder on the Android filesystem so I can remove it as an easy way of resetting preferences outside the app. It doesn't appear on file browsers I have although I'm still a bit unsure of the path with aliases etc._

You can remove the preferences file in Levure using the [prefsGetPreferenceFile](https://github.com/trevordevore/levure/wiki/helper-preferences#prefsGetPreferenceFile) function like this:

```
delete file prefsGetPreferenceFile("user")
```

Documentation for the Levure preferences commands and functions is [here](https://github.com/trevordevore/levure/wiki/helper-preferences#api).

_I was also having a problem using prefsSave of the Preferences helper. I was calling it from command PreShutdownApplication of app.livecodescript since I thought this was called automatically when the app is closed. Am I mistaken? It doesn’t seem to be executed when I close the app._

Levure calls `prefsSave` automatically right before shutdown, so you shouldn't need to call it again in `preShutDownApplication`.
