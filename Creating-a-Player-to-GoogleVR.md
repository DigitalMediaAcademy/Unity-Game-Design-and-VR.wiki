Creating a Player for VR is an interesting process. Basically, we need to create an object that has a camera, and let the GoogleVR SDK do the rest of the work by putting some prefabs into the scene.

**ASSEMBLING A PLAYER**

Step by step, let's get to it.

  1. To your scene add a new empty object and name it Player
  
  2. The player needs a camera. Move the Main Camera (create one if you don't have one) to a child of the Player Object, and make sure to set its positions to (0,0,0) so that it is centered in the Object.

![](https://lh3.googleusercontent.com/L1ZGTV4yCzTfFUzANlEMHp-2GSjireWUXWzTys9VNgK-wM9U_JORBs1m9XHauu5hatscCrAhBGYHMRVQTR9hr8UgRlszpt-5QX_mBdyv5aDRpw104kuP1O-mPFVF1M0hXJQ_C_Zo)   


   3. To the Camera you will attach 2 scripts from the GoogleVR SDK: **GvrAudioListener** and **GvrPointerPhysicsRaycaster**.

![](https://lh3.googleusercontent.com/WQxQZRd5cFPw_L3kNrptvJPiRdDLM2G_ShCX8Iqh8YJPjBMsHzXy7nhyKbFIdSb_VRIemfwRpR8YdRzJM1Rh5ToU-3fqzvGdjzpxAf3AOEO-045AZtJiew-6gZxZfSBeELHbNxRi)   

   4. Search your assets for a GvrReticlePointer prefab and attach it to the camera.

![](https://lh5.googleusercontent.com/nyzPA9CaAL6BAOpZQ11DE-JFd-JWw7YaOVrzroxLbUulK-IJPjJJkt7NTf9NW8niQ2sxIW1KM2yO3-UgXINfFGXRKFBBoUtpXafL2pThEERVqEmleUvLoaxjekY3kqlrmIUmLMKf)   


   5. Finally, we will add a couple new prefabs to get the scene working to allow us to test in the editor. Add the **GvrEditorEmulator** and the **GvrEventSystem** to the scene. The first prefab will allow us to simulate a person looking in the editor, and the other we will use later to make things happen. Here's everything that should be in there:

![](https://lh4.googleusercontent.com/lc9g8HF7SIvgsnXmcgoTuktdn7UBPQzGQsSQvyME2NgSCVfJ7WYeKzi_OMI2rjsOzM7u8p7v7LUodzyFGoIdJkCYEoIeJvbKOd8fLKGO34_esaD4es-OtE6h-EwnSH1JiqHG2KAP)