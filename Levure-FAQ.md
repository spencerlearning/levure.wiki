(Work in progress)

* [How do I add stacks to my application?](#how-do-i-add-stacks-to-my-application)
* [How do I configure and manage my application preferences?](preferences)
* How Do I Include Supporting Files/Folders When I Build My Application?
>
* [How do I password protect my application stacks?](How-do-I-password-protect-my-application-stacks%3F)
* If My Application Is Password Protected How Do I Unlock Certain Stacks At Runtime?

* How Do I Add Externals to My Application?
* How Do I Use RevDB With The Application Framework?
* How Can I Add A ReadMe File To My Application Distribution?
* What is the Best Way To Include the Data Grid Library?
>
* How Can I Specify Default Values For Preferences On A Computer That Has Never Run My Application?
* How Can I Notify My Application That The Value For A Preference Has Been Changed?
* How Do I Configure The Storage Locations For Application Data?
>
* How Do I Display A Splash Screen When My Application Launches?
>
* Specifying Which Files Your Application Can Open
* Creating Advanced File Type Filters

## How do I password protect my application stacks?

LiveCode allows you to set the password property of a stack in order to encrypt the scripts. While this is a useful feature it can be troublesome to password protect your stacks during development. Levure allows you to develop your application using unencrypted stacks and gives you the option of encrypting some or all of your stacks when you build a distribution with the packager.

To encrypt stacks in your distribution builds, do the following:

1. In `app.yml` set the `encrypt stacks` entry to true.

   ```
   encrypt stacks: true
   ```

2. Create an `.env` file alongside the app.yml file with `PASSWORD=YOUR_PASSWORD_HERE` in it.

   If you are using Git, don't commit the `.env` file to your version control repository.

3. If you want to leave some stacks unencrypted in your builds, you can override the `encrypt stacks` setting for specific stacks. Here is an example in `app.yml`:

   ```
   libraries:
    1:
      filename: my_unencrypted_library.livecodescript
      encrypt: false
    2:
      folder: my_folder_of_unencrypted_libraries
      encrypt: false
   ```

## How do I add stacks to my application?

In general, to add a stack to a Levure application, put the stack file in the appropriate subfolder in your `app` folder and make sure there is a corresponding entry in `app.yml`.

For user interface (UI) binary stacks, libraries, behaviors, frontscripts and backscripts, place the stack file in the corresponding subfolder in your `app` folder and if necessary edit the corresponding section in `app.yml`.

You can learn more about adding these types of stacks here:

* [ui](ui)
* [libraries](libraries)
* [behaviors](behaviors)
* [frontscripts and backscripts](frontscripts-and-backscripts)

To add a stack that doesn't fit into the above categories, or a stack that needs to be bundled with non-stack files for its operation, use the `app/helpers` folder and the `helpers` section in `app.yml`.

* [Learn about helpers](helpers)
