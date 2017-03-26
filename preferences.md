The `levure/framework/helpers/preferences` helper provides an API for managing your application preferences. By default this helper is enabled in `app.yml`.

```
helpers:
  1:
    folder: ./helpers
  2:
    filename: {{FRAMEWORK}}/helpers/preferences
```

On Macintosh OS X an external is used so that you can set preferences using the OS X APIs. On Windows, Linux, iOS, and Android preferences are stored in a file containing data serialized using arrayEncode.

## How to set a preference

You set a preference with the `appSetPref` command.

For example, this will set a preference named "my preference" to the value "my preference value":

```
appSetPref "my preference", "my preference value"
```

## How to get a preference

## How to set default preferences

