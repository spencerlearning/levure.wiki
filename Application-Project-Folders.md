The Levure Application Framework is the foundation that your application is built upon. Understanding how this foundation is designed will be helpful when working on your application.

Any application project based on the framework will have at least three different folders in the root of your project folder. They are:

- :file_folder: **framework**
- :file_folder: **packager**
- :file_folder: **my_app**

## The `framework` folder

- :open_file_folder: **framework**
  - **levure.livecodescript**
  - :file_folder: **helpers**

The `framework` folder contains the `levure.livecodescript` script-only LiveCode stack which has the levure library handlers and provides the primary framework functionality. You should not modify any code in this stack or in the supporting `framework/helpers` folder.

When your application starts up, the `levure.livecodescript` stack script is automatically opened and attached to your executable standalone stack as a behavior. The framework script is then placed into the message path with `start using` so the framework handlers are globally accessible throughout your application.

The `framework` folder also contains a `helpers` folder which adds additional functionality to the framework. The helpers in the `framework/helpers` folder should normally not be modified.

## The `packager` folder

- :open_file_folder: **packager**
  - **packager.livecodescript**

The `packager` folder contains the `packager.livecodescript` stack. This script uses your application's `app.yml` configuration file to bring together all the necessary resources to package and build the final application ready for distribution.

## The `my_app` folder

- :open_file_folder: **my_app**
  - **standalone.livecode**
  - **app.livecodescript**
  - **app.yml**
  - :open_file_folder: **components**
    - :open_file_folder: **my_app_UI**
      - **my_app_UI.livecode**
      - :open_file_folder: **behaviors**
        - **my_app_UI_behavior.livecodescript**
  - :file_folder: **helpers**
  - :file_folder: **libraries**
  - :file_folder: **behaviors**
  - :file_folder: **backscripts**
  - :file_folder: **frontscripts**

You should replace `my_app` with the name of your application, but for discussion purposes we will use `my_app` for the application name. The `my_app` folder is where your application-specific stacks, scripts, and resources are stored. This folder is where you will do almost all of the work for your application.

Next: [Your Application Folder]

launcher.rev (glxappLauncher): This is the "stub" stack that you will attach the Revolution engine to, or in other words, build as a standalone. This stack contains enough logic to load the glxapp_framework.dat stack. You should not have to modify any code in this stack.

application.dat (application): The ApplicationObject group of this stack is where the framework stores all of the information about your application. You should not modify anything in this group manually but rather use the API calls to manipulate it. It is appropriate to store any library stacks as substacks of this stack. It is also appropriate to add any buttons used as front/backscripts to this stack's card.

program.dat (program): This stack contains the UI of your application. You can store palettes, dialogs and other stacks related to your UI as substacks of this stack.
