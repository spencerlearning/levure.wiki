# Copy files

To include additional files and folders in your application distribution builds, use the `copy files` section in `app.yml`:

```
# app.yml

    copy files:
      all platforms:
      macos:
      windows:
      linux:
      ios:
      android:
```

## Examples

* [Include a file in the root of app folder](#include-a-file-in-the-root-of-app-folder)
* [Include a file in a nested folder in app folder](#include-a-file-in-a-nested-folder-in-app-folder)
* [Include a folder in the root of app folder](#include-a-folder-in-the-root-of-app-folder)
* [Include specific subfolders in nested folders in app folder](#include-specific-subfolders-in-nested-folders-in-app-folder)

## Include a file in the root of app folder

To copy a file in the root of the `app` folder into the same relative location in the distribution build...

- :open_file_folder: app
  - app.yml
  - app.livecodescript
  - standalone.livecode
  - file\_to\_copy.ext

...put this in the `copy files` section in `app.yml`:

```
copy files:
  all platforms:
    1:
      filename: ./file\_to\_copy.ext
  macos:
  windows:
  linux:
  ios:
  android:
```

To copy the file only on iOS and Android, do this:

```
copy files:
  all platforms:
  macos:
  windows:
  linux:
  ios:
    1:
      filename: ./file\_to\_copy.ext
  android:
    1:
      filename: ./file\_to\_copy.ext
```

## Include a file in a nested folder in app folder

To copy files in nested folders in the `app` folder into the same relative locations in the distribution build...

- :open_file_folder: app
  - app.yml
  - app.livecodescript
  - standalone.livecode
  - :open\_file\_folder: nested\_folder\_1
    - file\_to\_copy_1.ext
  - :open\_file\_folder: nested\_folder\_2
    - :open\_file\_folder: nested\_sub\_folder
      - file\_to\_copy_2.ext

...put this in the `copy files` section in `app.yml`:

```
copy files:
  all platforms:
    1:
      filename: ./nested\_folder\_1/file\_to\_copy_1.ext
      destination: ./nested\_folder\_1
    2:
      filename: ./nested\_folder\_2/nested\_sub\_folder/file\_to\_copy_2.ext
      destination: ./nested\_folder\_2/nested\_sub\_folder
  macos:
  windows:
  linux:
  ios:
  android:
```

## Include a folder in the root of app folder

To copy a folder in the root of the app folder with all its contents, including subfolders, into the same relative location in the distribution build...

- :open\_file\_folder: app
  - app.yml
  - app.livecodescript
  - standalone.livecode
  - :file_folder: folder\_to\_copy

...put this in the `copy files` section in `app.yml`:

```
copy files:
  all platforms:
    1:
      filename: ./folder\_to\_copy
  macos:
  windows:
  linux:
  ios:
  android:
```

## Include specific subfolders in nested folders in app folder

To copy specific subfolders in nested folders in the `app` folder into the same relative locations in the distribution build...

- :open_file_folder: app
  - app.yml
  - app.livecodescript
  - standalone.livecode
  - :open\_file\_folder: nested\_folder
    - :file\_folder: sub\_folder\_1
    - :file\_folder: sub\_folder\_2
    - :file\_folder: sub\_folder\_3

...put this in the `copy files` section in `app.yml`:

```
copy files:
  all platforms:
    1:
      filename: ./nested\_folder/sub\_folder\_1
      destination: ./nested\_folder
    2:
      filename: ./nested\_folder/sub\_folder\_2
      destination: ./nested\_folder
  macos:
  windows:
  linux:
  ios:
  android:
```
