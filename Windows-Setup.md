> We assume, that corresponding JRE and JDK versions as well as a recent version of Eclipse are installed.

### Android SDK
1. Download SDK Tools for Android [here](https://developer.android.com/sdk/index.html#Other) (You won't need Android Studio)
2. Install or unzip the SDK
3. Add the SDK to your Path (If you don't know how to do this, google it)
4. Open `SDK Manager`
5. Check the needed tools, Android Version and extras
   [![Android SDK - Packages to select](images/android-sdk-manager.png)](images/android-sdk-manager.png)
6. Click on `Install packages...`, it'll take some time

*Note:* For faster emulation make sure to use a VM like in this post: http://stackoverflow.com/questions/2662650/making-the-android-emulator-run-faster

### Android Device
You have two choices:

1. Use a real Android device - Just enable the USB-Debugging and you should be ready to go
2. Use a virtual device
  1. Click on `Tools -> Manage AVDs... -> Create...` or launch `AVD Manager`
  2. Set it up with your preferred settings, play around what suits you the best.
  3. Click on `OK`
  4. Now the virtual device should appear and you can start it with `Start...`

#### Troubleshooting
- If there's an error message in the info windows, about memory, make sure your HDD or SSD has enough space left. The Android VM eats a bit space.

### Appium
1. [Download Appium](http://appium.io/)
2. Install Appium
3. Start Appium and configure it as follows
   [![Appium configuration](images/appium-settings.png)](images/appium-settings.png)
   
   **Only needed, if SDK isn't found by Appium:**
   > The SDK Path isn't saved after exiting Appium, so make sure to set it again after launching Appium.
   
   **If you run in timeout issues:**
   > [![Custom Server Flags](images/appium-custom-server-flags.png)](images/appium-custom-server-flags.png)

   For the device name you can get a list of connected Android devices via `adb devices` [![ADB Devices](images/adb-devices.png)](images/adb-devices.png)

### Test Editor
1. [Download Test Editor](http://testeditor.org/de/downloads/)
2. To check if Test Editor works click on `Datei -> Demoprojekte erzeugen` and select `DemoWebTests`
3. Edit `TestSzenarien -> GoogleStartSzenario` and `TestSzenarien -> ApplikationStartSzenario` and change `starte Browser Firefox` to `starte Browser IE`
4. Before launching a test you need to modify the security settings of Internet Explorer. Make sure in every `Zone` the checkbox `Enable Protected Mode` has the same value (checked or unchecked)
5. To successfully launch the Google Tests, you have to edit `HOME/.testeditor/DemoWebTests/ElementList.conf` and change the values for `searchInput` and `searchButton`.
6. Now launch a test. The Tests `SucheAkquinetTest` and `SucheSignalIdunaTest` will probably fail, because the name of the google search field changed.

### Testona Licenceserver
Should only work in HAW Network: `27000@winstall`
