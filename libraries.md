The libraries folder sits alongside the `app.yml` file. It holds individual script-only stack files that will be opened on application startup and placed into the message path with `start using`.

## Update __libraries__ section in **app.yml**

Whenever you add a library stack to Levure, be sure to update the `libraries` section of `app.yml`. This is necessary for the framework to properly load your library stack at startup.

```
# app.yml
...
libraries:
  1:
    filename: [relative path to stack file within libraries folder]
    encrypt: Optional parameter that can override the `encrypt stacks` setting for this stack.
  2:
    folder: [relative path a folder with library stack files]
    encrypt: Optional parameter that can override the `encrypt stacks` setting for all stacks in the folder.
...
```
