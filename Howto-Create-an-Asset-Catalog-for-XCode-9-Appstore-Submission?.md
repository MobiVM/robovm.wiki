Thanks to @Majirefy for the detailed report!

I think most people will refer to this tutorial for building iOS game with LibGDX(https://frozenfractal.com/blog/2016/3/18/porting-libgdx-games-to-ios-for-apple-dummies-2/). Maybe LibGDX is the most common case for RoboVM.

Yes, in docs of RoboVM(http://docs.robovm.com/configuration.html#resource-processing), Asset catalogs is supported.

1. Generate **Assets.xcassets** folder.
Create an empty iOS project with Xcode 9, give it whatever name. Then refer to Assets.xcassets folder in left panel:

<img width="323" alt="2017-09-24 9 22 15" src="https://user-images.githubusercontent.com/3023607/30782981-78de5f64-a16e-11e7-9d69-93ae06934547.png">

2. Double click to open it. Xcode creates a default asset catalog named "AppIcon". Select "AppIcon", then add all icon size of your app.
To generate the icons required with the right names and sizes you can use one of the many icon Generator available online. e.g.:https://makeappicon.com

<img width="912" alt="2017-09-24 9 23 47" src="https://user-images.githubusercontent.com/3023607/30782996-ed5e7cca-a16e-11e7-9d20-be55fd16e42a.png">


3. Close this windows and save project. Then refer to this project's folder in Finder:

<img width="360" alt="2017-09-24 9 26 34" src="https://user-images.githubusercontent.com/3023607/30783008-0ff8360e-a16f-11e7-8400-ae2c6c3b0efa.png">

There will be a folder called "Assets.xcassets": 

<img width="592" alt="2017-09-24 9 27 13" src="https://user-images.githubusercontent.com/3023607/30783017-2eec05f4-a16f-11e7-8878-f0e547542b7c.png">

4. Open your RoboVM project's folder, then go to the folder where you set to save your iOS assets.
This folder will be like "data", "resource". To know which, just open "robovm.xml" file, there will be a node named "resources", and then it will tell you which folder RoboVM will refer to when building iOS app with given assets.

<img width="809" alt="2017-09-24 9 31 24" src="https://user-images.githubusercontent.com/3023607/30783053-c0dca860-a16f-11e7-8b08-559b330b7e1b.png">

In my case, it will be "data" folder, just under my iOS project's folder:

<img width="190" alt="2017-09-24 9 32 02" src="https://user-images.githubusercontent.com/3023607/30783063-dce01538-a16f-11e7-9ddc-6634ccf843b7.png">

5. Copy "**Assets.xcassets**" folder from the project we just created with Xcode 9 to "**data**" folder.

6. Modify your iOS project's "**Info.plist.xml**" file.
Under "dict" node, add like this:
<img width="365" alt="2017-09-24 9 35 04" src="https://user-images.githubusercontent.com/3023607/30783103-42adc9a0-a170-11e7-88bf-2dc2689abb9d.png">

Then comment out all the icon info in "**CFBundleIcons**", you will not use this anymore.
<img width="523" alt="2017-09-24 9 36 43" src="https://user-images.githubusercontent.com/3023607/30783124-7c5c8678-a170-11e7-9518-e57ccd299195.png">


First time I tried to upload the app I got the following error message:
ERROR ITMS-90022: "Missing required icon file. The bundle does not contain an app icon for iPhone / iPod Touch of exactly '57x57' pixels, in .png format for iOS versions < 7.0."

That´s because the icon generator I was using did not create icons for older devices.
If you are ok with excluding older devices, add the following Entry to your info.plist in your iOS folder.
`<key>MinimumOSVersion</key>`
`<string>7.0</string>`

All done!
Use gradle to build your app like before. New IPA file will bundled with AppIcon.