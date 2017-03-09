The `behaviors` folder sits alongside the `app.yml` file. It holds individual script-only stack files that will be opened on application startup and placed into the message path with `start using`.

Behaviors will be loaded into memory so that the stack is available globally. After the stack is loaded into memory the LoadBehavior message will dispatched to it. This enables a script only stack to set its own behavior.

## Update behaviors section in app.yml

Whenever you add a behavior stack to Levure, be sure to update the `behaviors` section of `app.yml`. This enables the framework to properly load your behavior stack at startup.

```
# app.yml
...
behaviors:
  1:
    filename: [relative path to stack file within behaviors folder]
    encrypt: Optional parameter that can override the `encrypt stacks` setting for this stack.
  2:
    folder: [relative path a folder with behavior stack files]
    encrypt: Optional parameter that can override the `encrypt stacks` setting for all stacks in the folder.
  ...
...
```
