The `levure` folder contains a copy of the Levure repository on Github.

* :open_file_folder: your_project_folder
  - :open_file_folder: levure
    - :file_folder: docs
    - :file_folder: framework
    - :file_folder: packager
    - :file_folder: sample_app
    - :file_folder: utils
  - :file_folder: your_application_folder

You should not directly modify any code in the `levure` folder. If you followed the [suggested setup for your project](https://github.com/spencerlearning/levure/wiki/Set-Up-Your-Project-Folder) then the `levure` folder is a git submodule that can easily be kept in sync with the Levure master on Github.

To update the `levure` folder submodule to the latest master version, enter the following on your terminal command line (make sure you are in the root of your project folder when you do this):

```
git submodule update --remote levure
```

