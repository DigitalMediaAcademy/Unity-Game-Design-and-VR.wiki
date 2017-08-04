The following are the steps needed to set up your build settings for both Android and for iOS for creating Cardboard apps.
Adapted from [https://developers.google.com/vr/unity/get-started](https://developers.google.com/vr/unity/get-started) to reflect changes in GoogleVR 1.6 and intended audience of DMA Students.
# Android
## Configure build settings

1. Go to **File > Build Settings**, select Android as the platform by highlighting it in the **Platform **list and click **Switch Platform**.
2. Click the **Player Settings...** button, revealing the _PlayerSettings_ section in the Inspector. Find the **Other Settings** section and do the following:
   * Enable **Virtual Reality Supported**. In the **Virtual Reality SDKs** section that appears below, select the **\+** icon, then select Cardboard as appropriate to add it to the list.
![](https://developers.google.com/vr/images/unity/vr-supported.png)
   * Enter a package name into the Bundle Identifier field (for example, com.dma.YourNameVR).
Enter a package name into the **Bundle Identifier** field (for example, com.yourdomain.VRUnityDemo).
   * Set the Minimum API Level drop-down menu to [Daydream] "Android 7.0 'Nougat' (API level 24)" or [Cardboard] "Android 4.4 'Kit Kat' (API level 19)" as appropriate.

# iPhone and iPod touch (iOS)
1. Open up the Build Settings by going to **File > Build Settings**.
2. Select **iOS** under **Platform**. After selecting iOS, click the **Switch Platform** button.
3. Click **Player Settings** to open the PlayerSettings panel in the Inspector.
4. In PlayerSettings, at the bottom under Settings for iOS, click **Resolution and Presentation** to expand that panel. Set the **Default Orientation** to **Auto Rotation**, and then uncheck all of the **Allowed Orientations for Auto Rotation** except for **Landscape Left**.
![](https://developers.google.com/vr/images/unity/auto-rotate.png)

5. Click **Other Settings** to expand that panel and choose the "Virtual Reality Supported". Under the "Virtual Reality SDKs" box, click the + sign and choose "Cardboard".
6. Find the **Bundle Identifier** field. Enter a valid package name for your application (such as com.dma.YourNameVR) Typically this is of the form: com.[yourcompany].[appname]
7. Plug in your iOS device via USB, and click **Build and Run**.

# Test it out!
## (Optional) Load and preview the demo scene
1. In the editor's project pane, navigate to the **Assets > Google VR > Demos > Scenes** folder and open the GVRDemo scene.
2. Press the **Play** button in Unity. In the Game view you should see a rendering with one or more cubes.
3. Press and hold the Alt key and move your mouse to simulate turning your head in VR. Press and hold the Control key and move the mouse to tilt your view.
