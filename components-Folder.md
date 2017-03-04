Alongside the `app.yml` file you will typically have a `components` folder. The `components` folder is where you will store the LiveCode binary stacks used for your user interface along with their behaviors.

## What is a `component`?

Each UI stack consists of at least one stack file that is the stack for the UI. If you are using version control with your application then it is recommended that you place a behaviors folder alongside the stack file. Create a script only stack for each script in your stack and place the scripts in this folder. Assign each script only stack file to the stackfiles property of the UI stack so that the behavior stacks will be loaded automatically when the stack is opened.

## Edit `components` section in `app.yml`
```
# app.yml
...
components:
  1:
    filename: [relative path to a specific component folder or a stack file within components folder]
    encrypt: Optional parameter that can override the `encrypt stacks` setting for this stack.
  2:
    folder: [path to folder containing components]
    encrypt: Optional parameter that can override the `encrypt stacks` setting for all stacks in the folder.
...
```