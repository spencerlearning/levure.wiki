## Contents

* [Overview](#overview)
* [Formatting](#formatting)
* [Settings](#settings)

## Overview

The `app.yml` file is a [YAML](https://en.wikipedia.org/wiki/YAML) text file where you specify the configuration settings for your application. This file sits alongside the `standalone.livecode` and `app.livecodescript` stack files in [your app folder](Your-App-Folder).

The `levure.livecodescript` (stack name `LevureFramework`) framework  uses the settings in `app.yml` when loading your application into the LiveCode IDE as well as when packaging your application for distribution.

In the `app.yml` file you can specify UI stacks, libraries, helpers, backscripts, and frontscripts to be loaded from any location on your computer, even the LiveCode User Extensions folder.

When your application is packaged into distribution builds, `app.yml` specifies the necessary resources that need to be brought together to build the final application.

## Formatting

1. All indentation is with spaces. Do not use tabs.

2. Make sure you use the same number of spaces for each indentation level. The current YAML parser is rather limited and may not load your configuration file correctly if you use two spaces to indent one level but three spaces to indent a different level. The best way to avoid problems is to stay consistent with the indentation used in the default `app.yml` file.

3. You enter the value for a setting by typing one space after the colon and then the setting value. Normally you will not use quotes around your settings values.

   ```
   name: My Application
   version: 1.0.0
   ```

4. You can add comments using the hash mark (#) either at the front or end of a line. You can add also add blank lines. Make sure there are no spaces at the front of the blank lines.

   ```
   # app.yml
   
   # This is a comment.
   
   name: My Application # This is another comment
   version: 1.0.0
   ```

5. In some cases there is a category and a list of settings. List members are denoted by a leading hyphen.

   ```
   helpers:
     - folder: ./helpers
     - filename: "[[FRAMEWORK]]/helpers/preferences"
   ```

6. Although you will normally not use quotes around your settings values, the exception is when you use the `[[FRAMEWORK]]` or `[[USER EXTENSIONS]]` variables. You see this in the `helpers` example above.

   The `[[FRAMEWORK]]` variable references the folder where the `levureFramework.livecodescript` file is located.

   The `[[USER EXTENSIONS]]` variable references the LiveCode User Extensions folder returned by the LiveCode function `revEnvironmentCustomizationPath()`.

## Settings

Here is the list of settings in the default `app.yml` file. You will use a text editor to enter your settings values.

You can also add your own arbitrary custom settings to the `app.yml` file. Any settings you add will be available via the `levureAppGet()` function.

GENERAL
* [name](#name)
* [version](#version)
* [build](#build)
* [encrypt stacks](#encrypt-stacks)
* [multiple instances](#multiple-instances)
>
* [relaunch in background](#relaunch-in-background)
* [shutdown when all windows are closed](#shutdown-when-all-windows-are-closed)
* [creator code](#creator-code)
* [application data folder](#application-data-folder)
* [preferences filename](#preferences-filename)

STACKS, HELPERS, AND EXTENSIONS
* [ui](ui#the-ui-section-in-appyml)
* [libraries](libraries)
* [behaviors](behaviors)
* [frontscripts](frontscripts-and-backscripts)
* [helpers](helpers)
* [extensions](extensions)

<br>

## name

You set `name` to the name of your application.

```
name: My Application
```

## version

You set `version` to the version number of your application. The version format is `x[.x[.x]]`

```
version: 1.0.0
```

## build

You set `build` to the build number of your application.

```
build: 5
```

## encrypt stacks

You set `encrypt stacks` to true or false.

```
encrypt stacks: false
```

If you set `encrypt stacks` to true, then you will need to create an `.env` file alongside the `app.yml` file with PASSWORD=YOUR_PASSWORD_HERE in it. If you are using version control, don't commit the `.env` file to your repository.

* [Learn about encrypting and unencrypting your application stacks](How-do-I-use-password-protection-for-my-application-stacks%3F)

## multiple instances

You set `multiple instances` to true or false. Set it to `true` if you want your application to support multiple instances when it is relaunched.

```
multiple instances: false
```

If `multiple instances` is `false` and you don't want the defaultStack to come forward when the user relaunches the application then set `relaunch in background` to true.

## relaunch in background

You set `relaunch in background` to true or false.

```
relaunch in background: false
```

When the `relaunch` message is sent to the standalone and processed by the framework, a `RelaunchApplication` message will be dispatched to the `app` stack. If your application requires any special logic for bringing windows forward then it should be handled here. If any command line parameters are passed to `relaunch` then the `ProcessCommandLineParameters` message will be dispatched to the `app` stack as well.

## shutdown when all windows are closed

You set `shutdown when all windows are closed` to true or false.

```
shutdown when all windows are closed: false
```

## creator code

If you have a creator code for your application registered with Apple, set it here. Otherwise leave it blank.
```
creator code:
```

## application data folder

In the `application data folder` section you set your `user` and `shared` application data storage locations.

* [Learn about setting up your application data folder](How-do-I-configure-my-application-data-storage-locations%3F)

## preferences filename

In the `preferences filename` section you set your `user` and `shared` preferences file names.

* [Learn about setting up your preferences](preferences)

## copy files

* [Learn about including additional files and folders in your application builds](How-do-I-include-additional-files-and-folders-in-my-application-builds%3F)


```
preferences filename:
  user:
    default: [optional default user preferences file name]
    macos: [com.mycompany.myapplication]
    windows: [MyApplication Preferences or com.mycompany.myapplication]
    linux: [MyApplication Preferences or com.mycompany.myapplication]
    ios: [com.mycompany.myapplication]
    android: [com.mycompany.myapplication]
  shared:
    default: [optional default shared preferences file name]
    macos: [com.mycompany.myapplication]
    windows: [MyApplication Preferences or com.mycompany.myapplication]
    linux: [MyApplication Preferences or com.mycompany.myapplication]
ui:
  - filename: [relative path to a specific `ui` folder or a stack file within `ui` folder]
    encrypt: true|false [optional parameter that can override the `encrypt stacks` setting for this stack]
  - folder: [path to folder containing `ui` components]
    encrypt: true|false [optional parameter that can override the `encrypt stacks` setting for all stacks in the folder]
libraries:
  - filename: [relative path to stack file within libraries folder]
    encrypt: true|false [optional parameter that can override the `encrypt stacks` setting for this stack]
  - folder: [relative path a folder with library stack files]
    encrypt: true|false [optional parameter that can override the `encrypt stacks` setting for all stacks in the folder]
  ...
frontscripts:
  - filename: [relative path to stack file within frontscripts folder]
    encrypt: true|false [optional parameter that can override the `encrypt stacks` setting for this stack]
  - folder: [relative path a folder with frontscript stack files]
    encrypt: true|false [optional parameter that can override the `encrypt stacks` setting for all stacks in the folder]
  ...
backscripts:
  - filename: [relative path to stack file within backscript folder]
    encrypt: true|false [optional parameter that can override the `encrypt stacks` setting for this stack]
  - folder: [relative path a folder with backscript stack files]
    encrypt: true|false [optional that can override the `encrypt stacks` setting for all stacks in the folder]
  ...
behaviors:
  - filename: [relative path to stack file within behaviors folder]
    encrypt: true|false [optional parameter that can override the `encrypt stacks` setting for this stack]
  - folder: [relative path a folder with behavior stack files]
    encrypt: true|false [optional parameter that can override the `encrypt stacks` setting for all stacks in the folder]
  ...
helpers:
  - filename: [relative path to folder containing helper]
    encrypt: true|false [optional parameter that can override the `encrypt stacks` setting for this stack]
  - folder: [relative path a folder with helper folders]
    encrypt: true|false [optional parameter that can override the `encrypt stacks` setting for all stacks in the folder]
  ...
extensions:
  - filename: [relative path to .lcm extension file]
  - folder: [relative path to folder containing .lcm extensions]
  ...

# PACKAGING
build folder: [relative path to your distribution builds folder. default is ../builds]
build profiles:
  all profiles:
    post build script: [relative path to LiveCode file that will be run post build]
    certificates:
      macos:
        name: [name of certificate to sign OS X applications with]
    copy files:
      all platforms:
        - filename: [relative path to file or folder that should be copied to build folder]
          destination: [relative destination folder without build folder]
        ...
      macos:
        ...
      windows:
        ...
      linux:
        ...
      ios:
        ...
      android:
        ...
    root auto update url: [URL where updates to your application can be found]
  development:
  beta:
  release:
```
