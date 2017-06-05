The purpose of the `app` script-only stack is to allow you to control the startup and shutdown operations for your application.

The `app` stack receives messages from `LevureFramework` during application startup and shutdown and has a handler for each message. You will edit the handlers in the `app` script to control when your application initialization and cleanup operations are called.

* [Learn about the app stack](app.livecodescript)

During startup, `LevureFramework` sends `app` a series of messages. Each message is sent at a different stage of the startup, enabling you to control the timing of your application initialization operations.

### PreloadApplication

The `PreloadApplication` handler in `app` is where you perform operations that need to happen before your application stacks specified in `app.yml` are loaded.

### InitializeApplication

The `InitializeApplication` handler in `app` is where you perform initialization operations that need to happen before your UI stack is opened. At this point all your application stacks specified in `app.yml`, except for your UI components, are loaded.

### OpenApplication

The `OpenApplication` handler in `app` is where you open your visible UI stack. Startup and initialization is finished.

### PreShutdownApplication

`LevureFramework` sends `app` the `PreShutdownApplication` message before the application shuts down. The `PreShutdownApplication` handler in `app` is where you perform any cleanup operations before shutdown.



The `app.livecodescript` stack file must be located directly alongside the `app.yml` file in [your app folder](Your-App-Folder). The stack must be named `app` in memory. It has the following handlers for handling framework messages:

* `PreloadApplication`: Perform operations before stacks, extensions, and externals in app.yml are loaded.

* `InitializeApplication`: Called after script-only stacks, extensions, and externals in app.yml are loaded. Perform initialization operations before UI stack is opened.

* `OpenApplication`: Called after InitializeApplication. Open UI stack.

* `PreShutdownApplication`: Called before the application shuts down. Perform any cleanup.

* `ProcessURL`: First parameter is line delimited list of urls that your app has been requested to process. Requires the `[[FRAMEWORK]]/helpers/files_and_urls` helper.

* `ProcessFiles`: First parameter is line delimited list of files that your application supports and that you should process. Requires the `[[FRAMEWORK]]/helpers/files_and_urls` helper.
