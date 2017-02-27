Your `my_app` application folder is where most of the work takes place when developing a Levure Framework application. This folder is where your all your application-specific stacks, scripts, and resources are stored. (NOTE: You should replace `my_app` with the name of your application, but for discussion purposes we will use the application name `my_app`.)

You can use the `sample_app` folder in the Levure project folder as a starting template for your `my_app` folder. Just copy and rename the `sample_app `folder to your application name.

Your `my_app` application folder structure will look similar to this:

- :open_file_folder: **my_app**
  - **[standalone.livecode](#standalonelivecode)**
  - **[app.livecodescript](#applivecodescript)**
  - **[app.yml](#appyml)**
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


## `standalone.livecode`

This is the binary "stub" stack that you will attach the LiveCode engine to, or in other words, build as an executable standalone. You will set the standalone settings of this stack using the LiveCode development environment, as described [here](http://lessons.livecode.com/m/4603/l/44282-building-standalone-applications).

The `standalone.livecode` does not have any scripts or user interface objects. It is a bare launcher stack whose sole purpose is to provide an executable that loads `framework/levure.livecodescript` as its behavior. Once the framework is loaded it handles the startup from there.

To properly load `framework/levure.livecodescript` as a behavior, two properties must be set on the `standalone.livecode` stack:

1. The behavior property must be set to `stack "levureFramework"`
2. The stackFiles property must be set to `levureFramework,../framework/levure.livecodescript`

   If you are using the `sample_app/standalone.livecode` stack as your starting point, these properties are already set.

## `app.livecodescript`

application.dat (application): The ApplicationObject group of this stack is where the framework stores all of the information about your application. You should not modify anything in this group manually but rather use the API calls to manipulate it. It is appropriate to store any library stacks as substacks of this stack. It is also appropriate to add any buttons used as front/backscripts to this stack's card.

## `app.yml`

program.dat (program): This stack contains the UI of your application. You can store palettes, dialogs and other stacks related to your UI as substacks of this stack.
