The following are the steps needed to set up your build settings for both Android and for iOS for creating Cardboard apps.

# Android
## Configure build settings

Go to **File > Build Settings**, select Android as the platform by highlighting it in the Platform list and click Switch Platform.
Click the Player Settings... button, revealing the PlayerSettings section in the Inspector. Find the Other Settings section and do the following:

Enable Virtual Reality Supported. In the Virtual Reality SDKs section that appears below, select the + icon, then select Daydream or Cardboard as appropriate to add it to the list.


Enter a package name into the Bundle Identifier field (for example, com.yourdomain.VRUnityDemo).
Set the Minimum API Level drop-down menu to [Daydream] "Android 7.0 'Nougat' (API level 24)" or [Cardboard] "Android 4.4 'Kit Kat' (API level 19)" as appropriate.
Load and preview the demo scene

In the editor's project pane, navigate to the Assets > Google VR > Demos > Scenes folder and open the GVRDemo scene.
[Daydream] Connect your controller phone (not the headset phone) to your computer using a USB cable. Start the Controller Emulator app on your controller phone.
Press the Play button in Unity. In the Game view you should see a stereo rendering with one or more cubes.
Press and hold the Alt key and move your mouse to simulate turning your head in VR. Press and hold the Control key and move the mouse to tilt your view.

[Daydream] Use the controller phone as a Daydream controller emulator.
[Cardboard] Click the mouse to send a trigger input.
