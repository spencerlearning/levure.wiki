The Levure Application Framework is the foundation that your application is built upon. Understanding how this foundation is designed will be helpful when working on your application.

## Application project folder structure

Any application project based on the framework will have at least 3 different folders in the root. They are:

- :file_folder: **framework**
- :file_folder: **packager**
- :file_folder: **your_app**

### The `framework` folder

- :open_file_folder: **framework**
  - **levure.livecodescript**
  - :file_folder: **helpers**

The `framework` folder contains the `levure.livecodescript` script-only LiveCode stack which has the levure library handlers and provides the primary framework functionality. You should not modify any code in this stack or in the supporting `framework/helpers` folder.

When your application starts up, the `levure.livecodescript` stack script is automatically opened and attached to your executable standalone stack as a behavior. The framework script is then placed into the message path with `start using` so the framework handlers are globally accessible throughout your application.

The `framework` folder also contains a `helpers` folder which adds additional functionality to the framework. The helpers in the `framework/helpers` folder should normally not be modified.

### The `packager` folder

- :open_file_folder: **packager**
  - **packager.livecodescript**

The `packager` folder contains the `packager.livecodescript` stack. This script uses your application's `app.yml` configuration file to bring together all the necessary resources to package and build the final application ready for distribution.

### The `myapp` folder

:open_file_folder: sample_app
  - **app.livecodescript**
  - **app.yml**
  - **standalone.livecode**
  - :open_file_folder: **components**
    - :open_file_folder: **myapp**
      - myapp.livecode
      - :open_file_folder: **behaviors**
        - myapp_view.livecodescript

Any application based on the framework will have at least 4 different stack files on disk. They are:

1) launcher.rev (named glxappLauncher in memory)

2) glxapp_framework.dat (named glxApplicationFramework in memory)

3) application.dat (named application in memory)

4) program.dat (named program in memory)

launcher.rev (glxappLauncher): This is the "stub" stack that you will attach the Revolution engine to, or in other words, build as a standalone. This stack contains enough logic to load the glxapp_framework.dat stack. You should not have to modify any code in this stack.



application.dat (application): The ApplicationObject group of this stack is where the framework stores all of the information about your application. You should not modify anything in this group manually but rather use the API calls to manipulate it. It is appropriate to store any library stacks as substacks of this stack. It is also appropriate to add any buttons used as front/backscripts to this stack's card.

program.dat (program): This stack contains the UI of your application. You can store palettes, dialogs and other stacks related to your UI as substacks of this stack.
