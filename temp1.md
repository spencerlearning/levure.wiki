The `ui` folder is where all stacks that can be displayed to the end user are stored. To add a user interface stack to your application do the following:

1. Create a folder in the `ui` folder that describes the stack(s) you want to add.
2. Create one or more stacks and place them in the folder you just created.

The next time you open your application in the LiveCode IDE you can reference the stacks by name in order to open them. Here is an example of what the `ui` folder would look like with with a stack in it:

* :open_file_folder: app
  * :open_file_folder: ui
    - :file_folder: document_editor
      - document_editor.livecode

If you plan on using version control software or prefer to edit your LiveCode scripts in a text editor then there are some additional steps:

1. Create a `behaviors` folder inside of the folder you created in step 1.
2. Store the scripts used in the ui stacks in the `behaviors` folder as script only stacks. Use the extension `.livecodescript`. The exception to this would be the scripts you attach to buttons or other controls that only call handlers stored in the script only stacks.
3. In the LiveCode IDE open the user interface stack and open the stack property inspector. Navigate to the **Stack Files** tab and add the script only stacks from the behaviors folder to the `stackfiles` property. This will allow the engine to load the script only stacks when opening the user interface stack.
4. Assign the script only stacks as the **behavior** of the appropriate controls in your user interface stack.

Here is an example of what the end result looks like in the file system:

* :open_file_folder: app
  * :open_file_folder: ui
    - :file_folder: document_editor
      - document_editor.livecode
      - :file_folder: behaviors
        - card.livecodescript
        - stack.livecodescript

While this is a bit of work to set up, you can now track changes made to your scripts using version control software. In LiveCode 9 the behaviors interface in the property inspector will have the ability to perform all of the above operations for you.
