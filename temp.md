I recently made the jump from LC 8.1.3 to 8.1.6 and am now getting an error when packaging for iOS. Basically, the packager builds successfully the first time and then fails on subsequent builds with this error:



However if the standalone settings are changed, such as changing the iOS Internal 
App ID, the packager will again build successfully the first time and then fail on subsequent builds.

Here is an example:

1. [Create a Levure application](https://github.com/trevordevore/levure/wiki/Creating-an-Application).

2. Accept the standalone settings defaults except:

   * On General pane, Select inclusions for the standalone application.
   * Uncheck all platforms except iOS.
   * On iOS pane, build for iPod, iPhone and iPad.
   * For profile, I used Wildcard

3. Run `levurePackageApplication "beta"` in the LC message box. The packager builds for iOS successfully.

4. Quit LC, re-run the standalone and `levurePackageApplication "beta"` in the message box. The packager fails with the error shown above.

5. Now change the Internal App ID (I changed it from _com.yourcompany.yourapp_ to _com.levure.test_) and try it again. The patterns repeats where the packager builds successfully the first time and then fails on subsequent attempts. Change the App ID again and the pattern repeats again.
