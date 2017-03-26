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

## How to set a preference to a value

You set an application preference to a value with the `appSetPref` command. If the preference does not already exist, it will be created and set to the value.

```
appSetPref "my preference name", "my preference value"
```

The full syntax is:

```
appSetPref <pKey>, <pValue>, <pUserOrShared>, <pType>
```

**Parameters**:

| Name | Description |
|:---- |:----------- |
| `pKey` |  Pass in name of preference to set. |
| `pValue` |  Pass in value to set preference to. This can be a string or an array. |
| `pUserOrShared` |  Pass in "shared" to set a pref in shared preferences. Leave empty for default behavior. |
| `pType` |  Pass in "binary" to force pref to be stored as binary (OS X). By default if value contains NULL then it will be stored as binary. |

## How to get a preference


You set a preference with the `appGetPref` function.

```
put the appGetPref("my preference name") into tPreferenceValue
```

**Summary**: Returns the folder where application data is stored for the application.

**Returns**: Path to folder

**Parameters**:

| Name | Description |
|:---- |:----------- |
| `pUserOrShared` |  Pass in `shared` for the shared folder path. Pass in `user` for the user folder path. Default is `user`. |

**Description**:

This handler combines the standard folder where application data is stored
on the current system with the application data folder defined in the `app.yml` file.

**Example**:
```
put levureApplicationDataFolder("user") into tUserDataFolder
```




## How to set default preference values

You set default preference values in a `prefs.yml` file that sits alongside `app.yml` in your `app` folder. You specify the default values by entering them as `key: value` pairs, one preference per line.

**IMPORTANT:** Do not use quote marks around your strings in `prefs.yml`.

```
my preference 1: my preference 1 default value
my preference 2: 100
my preference 3: true
```