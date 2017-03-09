The `components` folder sits alongside the `app.yml` file. The `components` folder is where you will store the LiveCode binary stacks for your user interface along with their behaviors.

## Contents
* [What is a component?](#what-is-a-component)
* [Set up a component](#set-up-a-component)
* [Set behavior and stackScripts properties](#set-behavior-and-stackscripts-properties)
* [Update components section in app.yml](#update-components-section-in-appyml)

## What is a component?

A component in Levure is a LiveCode binary stack along with its associated script-only stack behaviors. Most Levure applications will have at least one component that serves as the user interface for the application.

A component's binary stack will typically contain few or no scripts. Instead of having scripts embedded in the binary stack where they are inaccessible to version control, the scripts are separated out into script-only stacks and employed as behaviors. When the component's binary stack is opened, the scripts are attached to their respective objects (stack, cards, groups, buttons, etc.) as behaviors.

## Set up a component

Let's set up a hypothetical component named `application_ui` which is the user interface stack for an application. In the components folder it might look something like this:

* :open_file_folder: components
  - :open_file_folder: application_ui
    - application_ui_binary_stack.livecode
    - :open_file_folder: behaviors
      - application_ui_stack_behavior.livecodescript
      - application_ui_card_behavior.livecodescript
      - application_ui_group_behavior.livecodescript
      - application_ui_button_behavior.livecodescript

We see that the component is in a folder named `components/application_ui`. In that folder is a binary stack named `application_ui_binary_stack.livecode` which contains the main UI for the application without any scripts. Alongside the binary stack is a `behaviors` folder that contains all the scripts.

Each UI stack consists of at least one stack file that is the stack for the UI. If you are using version control with your application then it is recommended that you place a behaviors folder alongside the stack file. Create a script only stack for each script in your stack and place the scripts in this folder. Assign each script only stack file to the stackfiles property of the UI stack so that the behavior stacks will be loaded automatically when the stack is opened.

## Set behavior and stackScripts properties

For the script-only stacks in the component's `behaviors` folder to load properly, there are two conditions:

1. The `behavior` property must be set correctly in the binary stack and any of its objects that require scripts.

2. The `stackFiles` property of the binary stack must be set to include references to all of the component's script-only behavior stacks.

## Update components section in app.yml

Whenever you add a component to Levure, be sure to update the `components` section of the `app.yml` file. This is necessary for the framework to properly load your component at startup.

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