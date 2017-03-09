The Levure `framework folder` sits alongside [your application folder](https://github.com/spencerlearning/levure/wiki/Your-Application-Folder) in your [application project folder](https://github.com/spencerlearning/levure/wiki/Your-Application-Folder).

* :open_file_folder: your_application_project_folder
  - :open_file_folder: framework
    - levure.livecodescript
    - :file_folder: helpers
  - :file_folder: packager
  - :file_folder: utils
  - :file_folder: your_application_folder

The `framework` folder contains the `levure.livecodescript` script-only LiveCode stack which has the Levure library handlers and provides the primary framework functionality. You should not modify any code in this stack or in the supporting `framework/helpers` folder.

When your application starts up, the `levure.livecodescript` stack script is automatically opened and attached to your executable standalone stack as a behavior. The framework script is then placed into the message path with `start using` so the framework handlers are globally accessible throughout your application.

The `framework` folder also contains a `helpers` folder which adds additional functionality to the framework. The helpers in the `framework/helpers` folder should normally not be modified.
