The `ui` folder in [your app folder](Your-App-Folder) is where you store the user interface (UI) stacks for your application along with their associated script-only behavior stacks.

UI stacks must be binary LiveCode stacks (`.livecode` extension) because they have visual objects that are displayed to the user. You must use the LiveCode IDE to edit the appearance of UI stacks. However, you can separate out the scripts for a UI stack into script-only behavior stacks (`.livecodescript` extension) so they can be edited with a text editor and managed by version control.

## Adding UI stacks

To add user interface stacks to your application do the following:

1. Create a folder in the `ui` folder that describes the UI stack(s) you want to add.

2. Create one or more standard binary stacks in the LiveCode IDE and place them in the folder you just created.

The next time you open your application in the LiveCode IDE you can reference the UI stacks by stack name to open and display them.

For example, say you have a UI stack with file name `document_editor.livecode` and stack name `Document Editor`. The `ui` folder would look like this:

* :open_file_folder: app
  * :open_file_folder: ui
    - :open_file_folder: document_editor
      - document_editor.livecode

And you can open and display the stack by putting this line in a script:

```
go stack "Document Editor"
```

## Separating UI scripts into script-only behaviors

If you are using version control or prefer to edit your scripts with a text editor, then binary UI stacks present a problem because their embedded scripts are inaccessible outside the LiveCode IDE. The solution is to separate out the scripts for a UI stack into script-only behavior stacks.

After you follow the instructions above to add a UI stack, take these additional steps to separate the scripts into script-only behaviors :

### 1. Create a behaviors folder in the UI stack folder

Create a `behaviors` folder inside of the folder you created for your UI stack, alongside the UI stack file.

* :open_file_folder: app
  * :open_file_folder: ui
    - :open_file_folder: document_editor
      - document_editor.livecode
      - :file_folder: behaviors

### 2. Create script-only stacks for UI stack scripts

For each script in the UI stack that you want to separate, create a script only-stack with the extension `.livecodescript` and store it in the `behaviors` folder created above. The script for each object in the UI stack goes into its own script-only stack. The stack script, card scripts, group scripts, and other object scripts each go into separate script-only stacks.

Using our Document editor example, say we create a `document_editor.livecode` UI stack with no scripts and store it in a `document_editor` folder in the `ui` folder. Next we create script-only stacks containing the stack script and card script and store them in a `behaviors` folder. Our `document_editor` folder now looks like this:

* :open_file_folder: app
  * :open_file_folder: ui
    - :open_file_folder: document_editor
      - document_editor.livecode
      - :open_file_folder: behaviors
        - card.livecodescript
        - stack.livecodescript

It is up to you whether you separate some or all of the UI stack scripts into script-only stacks. The only reason you are separating the scripts is to make them accessible to version control or a text editor. You might choose to only separate larger scripts like stack, card, and group scripts and leave very small scripts for buttons and other controls embedded in the binary stack.

### 3. Add references to script-only stacks to stackFiles of UI stack

After creating your script-only stacks, the next step is to add references to the stacks to the `stackFiles` property of the UI stack. This makes the script-only stacks accessible to objects in the UI stack so the scripts can be loaded as behaviors of the objects.

To add script-only stack references using the LiveCode IDE, open the UI stack and then open the stack property inspector. Navigate to the __Stack Files__ tab and add the script-only stacks from the `behaviors` folder to the `stackfiles` property.

### 4. Assign the script-only stacks as behaviors

The final step is to assign each script-only stack as the behavior of its corresponding object in the UI stack. 

In the LiveCode IDE, you can use the property inspector for each object to set the behavior to the corresponding script-only stack.

You can also set the behaviors through scripting. In our Document Editor example, say the stack name of the UI stack `document_editor.livecode` is "Document Editor", the stack name of `stack.livecodescript` is "Stack Script", and the stack name of `card.livecodescript` is "Card Script". We can set the behaviors like this:

```
set the behavior of stack "Document Editor" to stack "Stack Script"
set the behavior of card 1 of stack "Document Editor" to stack "Card Script"
```

Now when the `document_editor.livecode` UI stack is opened in the application, the stack and card scripts are automatically opened and attached as behaviors to their respective objects.

While this is a bit of work to set up, you can now edit your scripts with a text editor outside the LiveCode IDE and track changes to your scripts using version control software.

In LiveCode 9 the behaviors interface in the property inspector will have the ability to perform all of the above operations for you.


When the UI binary stack is opened, the scripts are attached to their corresponding objects (stack, cards, groups, buttons, etc.) as behaviors.

The `ui` folder sits alongside the `app.yml` file in [your app folder](Your-App-Folder). The `ui` folder is where you store the LiveCode binary stacks for your user interface along with their behavior scripts.

## Contents
* [What is a UI component?](#what-is-a-ui-component)
* [Set up a UI component](#set-up-a-ui-component)
* [Set behavior and stackScripts properties](#set-behavior-and-stackscripts-properties)
* [Update ui section in app.yml](#update-ui-section-in-appyml)
* [Examples](#examples)

## What is a UI component?

## Set up a UI component

Let's set up a hypothetical UI component named `app_ui` which provides the user interface for an application. In the ui folder it might look something like this:

* :open_file_folder: app
  * :open_file_folder: ui
    - :open_file_folder: app_ui
      - app_ui_binary_stack.livecode
      - :open_file_folder: behaviors
        - app_ui_stack_behavior.livecodescript
        - app_ui_card_behavior.livecodescript
        - app_ui_group_behavior.livecodescript
        - app_ui_button_behavior.livecodescript

We see that the UI component is a folder named `app_ui`. In that folder is a binary stack named `app_ui_binary_stack.livecode` which contains the UI for the application without any scripts. Alongside the binary stack is a `behaviors` folder which contains all the scripts.

When the binary stack is opened, we want all the behaviors to be automatically loaded and attached to their corresponding objects in the binary stack. For that to happen, we must set the `stackScripts` and `behaviors` properties in the binary stack.

## Set behavior and stackScripts properties

For the script-only stacks in the UI component's `behaviors` folder to load properly, there are two conditions:

1. The `behavior` property must be set correctly in the binary stack and any of its objects that require scripts.

2. The `stackFiles` property of the binary stack must be set to include references to all of the component's script-only behavior stacks.

## Update ui section in app.yml

The default `app.yml` file that is created for a new application will automatically load any `ui` components located in the `app/ui` folder. You will only need to update the `app.yml` file if you need to change the load order, the encryption setting, or if you have stored the `ui` component elsewhere. Here are some syntax examples:

```
# app.yml
...
ui:
  - filename: [relative path to a specific component folder or a stack file within components folder]
    encrypt: Optional parameter that can override the `encrypt stacks` setting for this stack.
  - folder: [path to folder containing components]
    encrypt: Optional parameter that can override the `encrypt stacks` setting for all stacks in the folder.
...
```

## Examples

When a UI component is loaded, the UI binary stack is opened and the associated behavior scripts are opened and attached to their corresponding objects in the stack. The UI binary stack along with its behaviors is now in memory and available to your application.

There are three ways to load UI components in `app.yml`. The first way is to specify a folder that contains UI component folders. The second way is to target a specific UI component folder. The third way is to target a specific binary stack file within a UI component folder.

### Example 1

If you specify a folder containing UI component folders, then all UI components in the folder will be loaded.

To load all UI components in the `ui` folder, specify this in your `app.yml`:

```
ui:
  - folder: ./ui
```

### Example 2

The second method allows you to target a single UI component to load.

For example, to load an `about` UI component, specify this in your `app.yml`:

```
ui:
  - folder: ./ui/about
```

### Example 3

The third method allows you to target a single stack file to load. This is useful if you need to have a different encryption setting for a particular stack file.

For example, if your application is encrypted with a password but you have a UI component stack that shouldn't be password protected then you could do this:

```
ui:
  - filename: ./ui/about/about.livecode
    encrypt: false
  - folder: ./ui
```

The stack you target with `filename` will be added to the list of stack files first along with the encryption setting. Then the folder of UI components will be loaded. The framework will see that the `ui/about/about.livecode` stack file has already been loaded and will skip it when loading the stack files in the `./ui` folder thus leaving it unencrypted.
