Alongside the `app.yml` file you will typically have a `components` folder. The `components` folder is where you will store the LiveCode binary stacks used for your user interface along with their behaviors.

## What is a component?

A **component** in Levure is a LiveCode binary stack along with its associated script-only stack behaviors. Typically you use components for the visual user interface of your application. All or most of your scripts for the binary stack and its objects (cards, groups, buttons, etc.) will be separated out into script-only stacks and used as behaviors. When the binary stack is opened, the scripts are attached to their respective objects as behaviors.

Component behaviors are stored in a `components/component_name/behaviors` folder alongside the binary component stack.

Take for example a hypothetical component named `application_ui`, which is the main user interface stack for your application. In your components folder it might look something like this:

* :open_file_folder: components
  - :open_file_folder: application_ui
    - application_ui_binary_stack.livecode
    - :open_file_folder: behaviors
      - application_ui_binary_stack_behavior.livecodescript
      - application_ui_binary_card_behavior.livecodescript
      - application_ui_binary_group_behavior.livecodescript
      - application_ui_binary_button_behavior.livecodescript

We see that the component is contained in a folder named `components/application_ui`. In that folder is a binary stack named `application_ui_binary_stack.livecode` which contains the UI objects without scripts. Alongside the binary stack is a `behaviors` folder that contains all the scripts.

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