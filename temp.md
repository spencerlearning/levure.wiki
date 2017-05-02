On iOS, you cannot successfully build an application that has a folder named `resources` in the root of the `app` folder.

1. Follow the wiki instructions to [create a new project from master](https://github.com/trevordevore/levure/wiki/Set-Up-Your-Project-Folder).

2. Create a folder named `resources` in the root of the `app` folder alongside `app.yml` and put a file in the folder.

3. Add the folder to `copy files` in `app.yml`:

```
    copy files:
      all platforms:
        1:
          filename: ./resources
```

4. In Standalone Application Settings accept defaults except iOS is the only platform selected.

5. In message box, run `levurePackageApplication "beta"`. It builds much quicker than normal. Look at the contents of the generated iOS bundle. It is empty except for a single file.

6. Now change the folder name to `assets` or any other name, update `copy files` in `app.yml`, and rebuild. It builds normally and everything is in the iOS bundle as expected.

7. Now create a folder named `resources` inside the `assets` folder, add in a file so it isn't empty, and rebuild. Everything works fine.

Conclusion: On iOS you cannot have a folder named `resources` in the root of `app` folder. This issue does not occur with MacOS, Windows, or Android.

