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



## `app.yml`

program.dat (program): This stack contains the UI of your application. You can store palettes, dialogs and other stacks related to your UI as substacks of this stack.
