The build folder is where [the packager](https://github.com/spencerlearning/levure/wiki/packager) puts your packaged application distribution builds.

You can customize the name and location of the build folder, but by convention the name of the folder is `builds` and the location is in your project folder alongside your application folder.

* :open_file_folder: your_project_folder
  - :file_folder: builds
  - :file_folder: levure
  - :open_file_folder: your_application_folder
      - app.yml

Read the [packager documentation](https://github.com/spencerlearning/levure/wiki/packager) to learn more about what the packager puts into the build folder.

## Packaging an Application

Levure will package up an application for distribution. To package your application for a specific build profile call the following handler:

```
levurePackageApplication pBuildProfile
```

- Creates a folder named after the build profile in the `build folder`.
- Within that folder a folder is created using the version and build number.
- The packaged applications will be placed in folders for each platform you build your application for.
- Any files in your `copy files` settings will be copied over. Variable replacement will be performed on any files.
- If you are building on OS X and have configured a `certificate name` then the app will be signed.
- If you are building for a profile named "mas" or "Mac App Store" then the app will be signed, zipped up, and prepared for upload to the Mac App Store.
