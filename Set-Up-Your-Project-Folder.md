You can set up a new project using the Levure Setup Assistant, with or without Git.

1. Create a folder for your project.

2. In the LiveCode development environment, enter this command in the Message Box:

   ```
   go stack url "https://raw.githubusercontent.com/trevordevore/levure/master/utils/create-levure-application.livecode"
   ```

   The Levure Setup Assistant will download and open in LiveCode on your computer.

3. In the setup assistant, if are managing your project with Git then check the _Use Git_ checkbox. If you are not using Git then leave the _Use Git_ box unchecked.

4. Click the _Create Levure Application_ button and select the folder you created in step 1.

The setup assistant will create three folders in your project folder: `app`, `builds`, and ` levure`. Your project folder now looks like this:

* :open_file_folder: your_project_folder
  - :file_folder: app
  - :file_folder: builds
  - :file_folder: levure

### Your app folder

Your `app` folder is where you develop your application. The setup assistant provides you with a application skeleton you can use as a starting point. Learn more about your `app` folder here:

* [Your App Folder](Your-App-Folder)

### The builds folder

The `builds` folder is where Levure puts your application distribution builds. Learn more about your `builds` folder here:

* [Builds Folder](Builds-Folder)

### The levure folder

The `levure` folder holds the Levure framework and utilities. Learn more about the `levure` folder here:

* [Levure Folder](Levure-Folder)

## If you used the Git option

4. Add the Levure repository on Github to your project folder as a Git submodule. This will create a `levure` folder in your project folder. Adding the framework as a submodule allows you to easily keep it synced with the Levure master on Github.

   ```
   git submodule add https://github.com/trevordevore/levure.git levure
   ```

5. Copy the sample_app folder from the `levure` folder into the root of your project folder and rename it to your application name.

   ```
   cp -r levure/sample_app <your_application_folder_name>
   ```

   At this point your project folder should have this folder structure:

   * :open_file_folder: your_project_folder
     - :file_folder: app
     - :file_folder: builds
     - :file_folder: levure

6. Add the contents of your project folder to the Git staging area.

   ```
   git add .
   ```

7. Make your initial commit.

   ```
   git commit -m "Initial commit"
   ```

8. Change `stackScripts` property of `standalone.livecode` in your application folder.

   [BETTER YET: Add `levure/framework/levure.livecodescript` to `stackScripts` of `levure/sample_app/standalone.livecodescript`]

[NOTE: Need to make sure the packager and utils paths work for this application folder position.]

Next: [Your Application Folder](https://github.com/spencerlearning/levure/wiki/Your-Application-Folder)
