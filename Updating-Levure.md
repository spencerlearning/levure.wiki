Levure is an ongoing project so it is important to keep it updated for bug fixes and improvements.

The Levure framework and supporting utilities are entirely contained in the `levure` folder in your project folder. The `levure` folder is a copy of the Levure project on Github. It is a good idea to keep your `levure` folder regularly updated to the latest version of the [Levure master on Github](https://github.com/trevordevore/levure).

   * :open_file_folder: your_project_folder
     - :file_folder: app
     - :file_folder: builds
     - :file_folder: levure

How you update your `levure` folder depends on whether or not you are using Git.

### How to update Levure without Git

If you are updating without Git, the easiest way is to download a copy of the latest Levure master from Github and replace the entire `levure` folder in your project folder.

1. Go to the Github project: [https://github.com/trevordevore/levure](https://github.com/trevordevore/levure).

2. Click the  _Clone or download_ button.

3. Click _Download ZIP_. The `levure-master.zip` file will be downloaded onto your computer.

4. Unzip `levure-master.zip` to get the `levure-master` folder.

5. Move the `levure-master` folder into your project folder.

6. Delete the old `levure` folder from your project folder.

7. Rename the `levure-master` folder to `levure`.

### How to update Levure with Git

```
git submodule update --remote levure
```
