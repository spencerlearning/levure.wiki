The `levure/framework/helpers/preferences` helper provides an API for managing your application preferences. By default this helper is enabled in `app.yml`.

```
helpers:
  1:
    folder: ./helpers
  2:
    filename: {{FRAMEWORK}}/helpers/preferences
```

On Macintosh OS X an external is used so that you can set preferences using the OS X APIs. On Windows, Linux, iOS, and Android preferences are stored in a file containing data serialized using arrayEncode.

