How to set up initial folders and templates for a new Levure-based project. You will need to have git installed on your computer for these instructions to work.

1. Create a folder for your project.

2. Open your command line terminal and change directories into your project folder.

   ```
   cd <your project folder>
   ```

3. From the command line, create a git repository in your project folder.

   ```
   git init
   ```

4. Add the Levure repository on Github to your project folder as a git submodule. This will create a `levure` folder in your project folder. Adding the framework as a submodule allows you to easily keep it updated from the Levure master on Github.

   ```
   git submodule add https://github.com/trevordevore/levure.git levure
   ```

5. Copy the sample_app folder from the `levure` folder into the root of your project folder and rename it to your application name.

   ```
   cp -r levure/sample_app <your_app_folder_name>
   ```

   At this point your project folder should have this folder structure:

   * :open_file_folder: your_project_folder
     - :file_folder: levure
     - :file_folder: your_application_folder

6. Add the contents of your project folder to the git staging area.

   ```
   git add .
   ```

7. Make your initial commit.

   ```
   git commit -m "Initial commit"
   ```

8. Change `stackScripts` property of `standalone.livecode` in your application folder.

   [OR BETTER YET: Add `levure/framework/levure.livecodescript to `stackScripts` of `levure/sample_app/standalone.livecodescript`]

Now your project folder structure looks like this:

* your_project_folder
  - levure
  - your_app

Need to make sure the packager and utils paths work for `your_app`.




The Levure Application Framework is the foundation that your application is built upon. Understanding how this foundation is designed will be helpful when working on your application.

Any application project based on the framework will have at least three different folders in the root of your project folder. They are:

- :open_file_folder: My Application Project Folder
  - :file_folder: framework
  - :file_folder: packager
  - :file_folder: my_app

## The `framework` folder

- :open_file_folder: framework
  - levure.livecodescript
  - :file_folder: helpers

The `framework` folder contains the `levure.livecodescript` script-only LiveCode stack which has the levure library handlers and provides the primary framework functionality. You should not modify any code in this stack or in the supporting `framework/helpers` folder.

When your application starts up, the `levure.livecodescript` stack script is automatically opened and attached to your executable standalone stack as a behavior. The framework script is then placed into the message path with `start using` so the framework handlers are globally accessible throughout your application.

The `framework` folder also contains a `helpers` folder which adds additional functionality to the framework. The helpers in the `framework/helpers` folder should normally not be modified.

## The `packager` folder

- :open_file_folder: packager
  - packager.livecodescript

The `packager` folder contains the `packager.livecodescript` stack. This script uses your application's `app.yml` configuration file to bring together all the necessary resources to package and build the final application ready for distribution.

## The `my_app` folder

- :open_file_folder: my_app
  - standalone.livecode
  - app.livecodescript
  - app.yml
  - :open_file_folder: components
    - :open_file_folder: my_app_UI
      - my_app_UI.livecode
      - :open_file_folder: behaviors
        - my_app_UI_behavior.livecodescript
  - :file_folder: helpers
  - :file_folder: libraries
  - :file_folder: behaviors
  - :file_folder: backscripts
  - :file_folder: frontscripts

You should replace `my_app` with the name of your application, but for discussion purposes we will use `my_app` for the application name. The `my_app` application folder is where your application-specific stacks, scripts, and resources are stored. This folder is where you will do most of the work for your application.

Next: [Your Application Folder](https://github.com/spencerlearning/levure/wiki/Your-Application-Folder)
