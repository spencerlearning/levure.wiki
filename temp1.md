On Android, Levure automatically creates an `Application Support` folder in the `Documents` folder for the app. The application data folder for your app is created within the Application Support folder using the name defined by your `application data folder` setting in the `app.yml` file.

So if your `app.yml` setting looks like this:

```
# app.yml

application data folder:
  user:
    android: myAppName
```

Your application data folder will be `~/Documents/Application Support/myAppName`, where `~` is used to represent your app root.

**Do not use the bundle identifier** (com.mycompany.myapplication) for the Android `application data folder` setting. This may cause an error. You cannot leave the setting blank, so use anything but the bundle identifier (I will be changing the example in the Wiki).

When writing your app, you will always get the path to the application data folder with [levureApplicationDataFolder](https://github.com/trevordevore/levure/wiki/Levure-API#levureApplicationDataFolder) so once it is set up you don't need remember the details.

Are you able to get it working on Android now?
