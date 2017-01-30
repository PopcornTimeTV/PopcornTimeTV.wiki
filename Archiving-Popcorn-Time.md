### Requirements

* Ability to [build Popcorn Time](https://github.com/PopcornTimeTV/PopcornTimeTV/wiki/Building-PopcornTime) and conform to all associated requirements.
* iTunes 12.0+ (Included with macOS Sierra).
* [Cydia Impactor](https://cydia.saurik.com/api/latest/1).

## Archiving the project

Open `.xcworkspace` file and select the scheme you want to archive for. Change the build device to **"Generic (Platform) Device"**.

![Generic Device](https://i.imgur.com/OSpcgjK.png)

Select **Product->Archive** in the menubar. 

![Archive](https://i.imgur.com/buuNczc.png)

Once completed, Xcode will present the organiser window. On the off chance it doesn't, navigate to **Window->Organiser**.

![Organiser](https://i.imgur.com/FtzTlD3.png)

## Copying .app to desktop:

Right click on the archive file and choose: **"Show in Finder"**.

![Show Archive](https://i.imgur.com/7q57zmU.png)

Right click on the .xcarchive file and choose: **"Show Package Contents"**.

![Show Contents](https://i.imgur.com/p8M1jtg.png)

Once inside, navigate to **Products/Applications** and copy the **"PopcornTime"** file to your desktop.

## Converting .app to .ipa:

Open iTunes and navigate to the **"Apps"** section in the drop down menu.

![Apps section](https://i.imgur.com/8nqCYyq.png)

Once there, drag the **"PopcornTime"** file on your desktop into the iTunes window.

![Into iTunes](https://i.imgur.com/h9LToFP.png)

Locate **"PopcornTime"** and right-click on the app and choose **"Show in Finder"** and copy the `.ipa` file to your desktop.

![IPA](https://i.imgur.com/hvvWDKL.png)

## Resigning and installing to device:

Open Impactor and connect your device. Once the device has been connected and recognised, drag the `.ipa` file into the window.

![Impactor](https://i.imgur.com/RJx6zDo.png)

Follow the on screen instructions and the app will install to your device.

If you have any issues, do not hesitate to [create an issue](https://github.com/PopcornTimeTV/PopcornTimeTV/issues/new)