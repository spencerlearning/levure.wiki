The `frontscripts` and `backscripts` folders sit alongside the `app.yml` file. They hold individual script-only stack files that will be opened on application startup.

* Scripts in the `frontscripts` folder are loaded using `insert script of <stack> into front`.
* Scripts in the `backscripts` folder are loaded using `insert script of <stack> into back`.

## Update frontscript and backscript sections in app.yml

Whenever you add frontscript or backscript stacks to Levure, be sure to update the corresponding sections of `app.yml`. This enables the framework to properly load your frontscripts and backscripts at startup.

```
# app.yml
...
frontscripts:
  1:
    filename: [relative path to stack file within frontscripts folder]
    encrypt: Optional parameter that can override the `encrypt stacks` setting for this stack.
  2:
    folder: [relative path a folder with frontscript stack files]
    encrypt: Optional parameter that can override the `encrypt stacks` setting for all stacks in the folder.
  ...
backscripts:
  1:
    filename: [relative path to stack file within backscript folder]
    encrypt: Optional parameter that can override the `encrypt stacks` setting for this stack.
  2:
    folder: [relative path a folder with backscript stack files]
    encrypt: Optional parameter that can override the `encrypt stacks` setting for all stacks in the folder.
  ...
...
```
