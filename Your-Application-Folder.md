Your application folder is where most of your work takes place when developing a Levure framework application. This folder is where your application-specific stacks, scripts, and resources are stored.

You can use the `sample_app` folder in the Levure project folder as a starting template for your application folder. Just copy and rename the `sample_app `folder to your application name.

Your application folder structure will look similar to this:

- :open_file_folder: my_app
  - [standalone.livecode](https://github.com/spencerlearning/levure/wiki/standalone.livecode)
  - [app.yml](https://github.com/spencerlearning/levure/wiki/app.yml)
  - [app.livecodescript](https://github.com/spencerlearning/levure/wiki/app.livecodescript)
  - :open_file_folder: [components](https://github.com/spencerlearning/levure/wiki/components)
    - :open_file_folder: my_app_UI
      - my_app_UI.livecode
      - :open_file_folder: behaviors
        - my_app_UI_stack_behavior.livecodescript
        - my_app_UI_card_behavior.livecodescript
        - my_app_UI_group_behavior.livecodescript
        - my_app_UI_field_behavior.livecodescript
  - :file_folder: [libraries](https://github.com/spencerlearning/levure/wiki/libraries)
  - :file_folder: [behaviors](https://github.com/spencerlearning/levure/wiki/behaviors)
  - :file_folder: [helpers](https://github.com/spencerlearning/levure/wiki/helpers)
  - :file_folder: [frontscripts](https://github.com/spencerlearning/levure/wiki/frontscripts-and-backscripts)
  - :file_folder: [backscripts](https://github.com/spencerlearning/levure/wiki/frontscripts-and-backscripts)
  - :file_folder: [extensions](https://github.com/spencerlearning/levure/wiki/extensions)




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

