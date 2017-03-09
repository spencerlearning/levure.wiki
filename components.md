The `components` folder sits alongside the `app.yml` file in [your application folder](https://github.com/spencerlearning/levure/wiki/Your-Application-Folder). The `components` folder is where you store the LiveCode binary stacks for your user interface along with their behaviors.

## Contents
* [What is a component?](#what-is-a-component)
* [Set up a component](#set-up-a-component)
* [Set behavior and stackScripts properties](#set-behavior-and-stackscripts-properties)
* [Update components section in app.yml](#update-components-section-in-appyml)
* [Examples](#examples)

## What is a component?

A component in Levure is a LiveCode binary stack along with its associated script-only stack behaviors. Most Levure applications will have at least one component that serves as the user interface for the application.

A component's binary stack will typically contain few or no scripts. Instead of having scripts embedded in the binary stack where they are inaccessible to version control, the scripts are separated out into script-only stacks and employed as behaviors. When the component's binary stack is opened, the scripts are attached to their associated objects (stack, cards, groups, buttons, etc.) as behaviors.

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

When the binary stack is opened, we want all the behaviors to be automatically loaded and attached to their associated objects in the binary stack. For that to happen, we must set the `stackScripts` and `behaviors` properties in the binary stack.

## Set behavior and stackScripts properties

For the script-only stacks in the component's `behaviors` folder to load properly, there are two conditions:

1. The `behavior` property must be set correctly in the binary stack and any of its objects that require scripts.

2. The `stackFiles` property of the binary stack must be set to include references to all of the component's script-only behavior stacks.

## Update components section in app.yml

Whenever you add a component to Levure, be sure to update the `components` section of the `app.yml` file. This enables the framework to properly load your component at startup.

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

## Examples

There are three ways to load components in `app.yml`. The first way is to specify a folder containing folders of components. The second is to target a specific folder containing the component. The third is to target a specific stack file within the component folder.

### Example 1

If you specify a folder containing folders of components then the framework will add all files ending with *.livecode or *.livecodescript to the list of stack files available to the application.

To load all stacks in all components in the `components` folder, specify this in your `app.yml`:

```
components:
  1:
    folder: ./components
```

### Example 2

The second method allows you to target a single component folder to load. The framework will add all files ending with *.livecode or *.livecodescript to the list of stack files available to the application.

For example, to load all stacks in the `components/templates` folder specify this in your `app.yml`:

```
components:
  1:
    folder: ./components/templates
```

### Example 3

The third method allows you to target a single stack file to load. This is useful if you need to have a different encryption setting for a particular stack file.

For example, if your application is encrypted with a password but you have a component that shouldn't be password protected then you could do this:

```
components:
  1:
    filename: ./components/templates/templates.livecode
    encrypt: false
  2:
    folder: ./components
```

The stack you target with `filename` will be added to the list of stack files first along with the encryption setting. Then the folder of components will be loaded. The framework will see that the `components/templates/templates.livecode` stack file has already been loaded and will skip it when loading the stack files in the `./components` folder thus leaving it unencrypted.
