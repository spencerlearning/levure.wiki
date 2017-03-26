The `levure/framework/helpers/preferences` helper provides an API for managing your application preferences. By default this helper is enabled in `app.yml`:

```
# app.yml

helpers:
  1:
    folder: ./helpers
  2:
    filename: {{FRAMEWORK}}/helpers/preferences
```

On Macintosh OS X an external is used so that you can set preferences using the OS X APIs. On Windows, Linux, iOS, and Android preferences are stored in a file containing data serialized using arrayEncode.

## How to set a preference

You set a preference with the `appSetPref` command.

```
appSetPref "my preference name", "my preference value"
```

## How to get a preference


You set a preference with the `appGetPref` function.

```
put the appGetPref("my preference name") into tPreferenceValue
```

## How to set default preference values

You set default preference values in a `prefs.yml` file that sits alongside `app.yml` in your `app` folder. You specify the default values by entering them as `key: value` pairs, one preference per line.

**IMPORTANT:** Do not use quote marks around your strings in `prefs.yml`.

```
my preference 1: my preference 1 default value
my preference 2: 100
my preference 3: true
```