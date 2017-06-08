The `levure.livecodescript` script-only stack file provides the primary framework functionality. It has the stack name `levureFramework` when it is open in memory while your application is running.

You should not edit the `levure.livecodescript` file. You can keep it updated to latest version by [updating the Levure folder](Updating-Levure) in your application project folder.

* :open_file_folder: your_application_project_folder
  - :file_folder: app
  - :file_folder: builds
  - :open_file_folder: levure
    - :open_file_folder: framework
      - [levure.livecodescript](levure.livecodescript)
      - :file_folder: helpers


When your application is started with the standalone, the `levure.livecodescript` file is opened and its `levureFramework` script is attached to the standalone stack or executable as a behavior. The `levureFramework` script is then placed into the message path with `start using` so the framework handlers are globally accessible throughout your application.


The `levure/framework/levure.livecodescript` stack file provides the primary framework functionality. When your application starts, the `levure.livecodescript` file is opened and its `levureFramework` script is attached to your standalone stack or executable as a behavior. The `levureFramework` script is then placed into the message path with `start using` so the framework handlers are globally accessible throughout your application.


When `LevureFramework` is first loaded it manages the startup of your application by performing a series of actions:

1. Load the contents of the `app.yml` file into an array so its configuration settings are accessible to the framework.

2. Load `app.livecodescript` which has the stack name `app` in memory.

3. Load any externals specified in `app.yml`.

4. Load any helpers specified in `app.yml` whose `preload` property is true. Any helper included with the framework is preloaded.

5. Create application data folders as specified in `app.yml`.

6. Dispatch `PreloadApplication` to the `app` stack.

7. Load remaining application assets as specified in `app.yml`. Extensions, libraries, backscripts, frontscripts are loaded into memory. UI stacks are added to list of stackFiles of the `app` stack.

8. Dispatch `InitializeApplication` to `app` stack.

9. Dispatch `OpenApplication` to `app` stack.


## levureFramework

The framework logic is located in the `levureFramework` stack script in the `levure.livecodescript` file. This script must be assigned as the behavior of another stack which is assumed to be the `standalone.livecode` stack. The `levureInitializeAndRunApplication` will initialize and load the framework. Here is what happens during loading:

1. If an sAppA script local exists and the stack is running in the development environment then use values from that. It means the app has been packaged. Otherwise load the `app.yml` file, searching first alongside the `standalone.livecode` stack file and then directly within any folders that are alongside the `standalone.livecode` stack. If `app.yml` is not found then app cannot be loaded.
2. Process any command line arguments using the `app_files_and_urls` helper (if `app.yml` explicitly loads this helper).
3. Load `app.livecodescript` from folder containing the `app.yml` file.
4. Load externals.
5. Load helpers whose "preload" property is true. Any helper that ships with the framework is preloaded. When a helper is loaded all extensions, libraries, backscripts, and frontscripts that make up a helper will be loaded. UI stacks are added to list of stackFiles of the `app` stack.
6. Create application data folders.
7. Dispatch `PreloadApplication` to the `app` stack.
8. Load remaining application assets. Extensions, libraries, backscripts, frontscripts are loaded into memory. UI stacks are added to list of stackFiles of the `app` stack.
9. Dispatch `InitializeApplication` to `app` stack.
10. Dispatch `OpenApplication` to `app` stack.
