The Levure Framework makes it easy to create and use application data folders for each of the platforms your application runs on. The application data folder is where your application stores data that the user should not directly interact with. For example saved game data, plugins, temporary and cached files. Basically anything your application needs to store that is hidden from the user.

## Set application data folder locations in app.yml

You set your application data folder settings in `app.yml`:

```
application data folder:
  user:
    default:
    macos:
    windows:
    linux:
    ios:
    android:
  shared:
    default:
    macos:
    windows:
    linux:
```

## Examples

You can set a default application data folder for all platforms and then override it for specific platforms. So this:

```
application data folder:
  user:
    default: com.mycompany.myapplication
    macos:
    windows: My Application
    linux:
    ios:
    android:
```

Will cause your application to create and use these user application data folders:

| Platform | Application Data Folder |
| ---- | ----------- |
| Mac OS |  ~/Library/Application Support/com.mycompany.myapplication |
| Windows |  C:\\Users\\[user name]\\AppData\\Roaming\\My Application |
| iOS |  ~/Library/Application Support/com.mycompany.myapplication |
| Android |  ~/Documents/Application Support/com.mycompany.myapplication |
