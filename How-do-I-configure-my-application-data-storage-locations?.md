The Levure Framework simplifies creating application data folders for each of the platforms your application runs on. 

Basically anything you want your application to store and be inaccessible to the user.

The Application Data folder can be used to store configuration files, saved games data, or any other types of files that the user should not directly interact with.

It contains many important data such as program settings, IE cookies, toolbar settings, IE browsing history, temporary files created by applications, Libraries, send to items, templates and many more.

The Application Data folder is where Applications store their "Data", mainly user preferences, like window positions, custom tool bars, and such.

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
