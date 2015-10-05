## Windows Setup

### Android SDK
1. Download SDK Tools for Android [here](https://developer.android.com/sdk/index.html#Other) (You won't need Android Studio)
2. Install or unzip the SDK
3. Add the SDK to your Path (If you don't know how to do this, google it)
4. Open `SDK Manager`
5. Check the needed tools, Android Version and extras
   [![Android SDK - Packages to select](images/android-sdk-manager.png)](images/android-sdk-manager.png)
6. Click on `Install packages...`, it'll take some time

### Android Device
You have two choices:

1. Use a real Android device - Just enable the USB-Debugging and you should be ready to go
2. Use a virtual device
  1. Click on `Tools -> Manage AVDs... -> Create...`
  2. Set it up with your preferred settings, play around what suits you the best.
  3. Click on `OK`
  4. Now the virtual device should appear and you can start it with `Start...`

#### Troubleshooting
- If there's an error message in the info windows, about memory, make sure your HDD or SSD has enough space left. The Android VM eats a bit space.

### Appium
