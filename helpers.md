The `helpers` folder sits alongside the `app.yml` file. The `helpers` folder is for files that work together to add a specific piece of functionality to an application. The folder can contain stack files meant to be used for UI, libraries, frontscripts, or backscripts. It can also contain externals or extensions.

## Update helpers section in app.yml

Whenever you add a helper to Levure, be sure to update the `helpers` section of `app.yml`. This enables the framework to properly load your helper at startup.

```
# app.yml
...
helpers:
  1:
    filename: [relative path to folder containing helper]
    encrypt: Optional parameter that can override the `encrypt stacks` setting for this stack.
  2:
    folder: [relative path a folder with helper folders]
    encrypt: Optional parameter that can override the `encrypt stacks` setting for all stacks in the folder.
  ...
...
```
