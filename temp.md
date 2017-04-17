I tested preferences on Windows and found that the preferences file was put alongside the application data folder instead of inside the application data folder. My understanding is the preferences file should go in the root of the application data folder on all platforms except for MacOS. iOS preferences location may change later but for now it also goes in the root of application data folder.

In looking at the preferences folder code, it seems somewhat confusing (to me at least) and to duplicate a lot of the functionality of `levureApplicationDataFolder`. This PR uses `levureApplicationDataFolder` and simplifies the code for defining the preferences folder as the root of the application data folder for most platforms.




I updated to the current master and packager and it is still not running the starter app on android. I tried it on ios and it successfully runs the starter app on my iPad, but oddly enough it is showing the `levure/framework` path in the stackFiles, the same as Android.

Here is a summary:

| Platform | `stackFiles` in standalone `openStack` | Runs app |
| ---- | ----------- | ----- |
| MacOS | levureFramework,levure.livecodescript  | Yes |
| Windows | levureFramework,levure.livecodescript  | Yes |
| iOS | levureFramework,../levure/framework/levure.livecodescript  | Yes (!) |
| Android | levureFramework,../levure/framework/levure.livecodescript  | No |




I built for ios using tdk-mobile-packager and it worked well except it did not appear to include `levure.livecodescript` in the bundle. The result was the standalone loaded and ran on my iPad but the application did not load. Here are the contents of the bundle built from the starter app:



The good news is the bundle was built without errors, the bundle loaded and ran on an iPad via Xcode, and the `helpers` and `ui` folders in the bundle have the correct contents. The missing `levure.livecodescript` seems like the only problem.

1. Follow the wiki instructions to [create a new project from master](https://github.com/trevordevore/levure/wiki/Set-Up-Your-Project-Folder).

2. Update `levure.livecodescript` and `packager.livecodescript` with the versions from tdk-mobile-packager.

3. Open `standalone.livecode` in a new instance of Livecode.

3. In Standalone Application Settings accept defaults except iOS is the only platform selected.

4. In message box, run `levurePackageApplication "beta"`. It builds successfully!

5. Drag the ios build to Xcode Devices and then run it on iPad.
