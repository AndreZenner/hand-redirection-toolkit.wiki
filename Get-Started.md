In this section, we will give you a very short introduction to the toolkit by guiding you to get started with a simple test redirection scenario. If you want to create your own redirection scenario or test a new redirection algorithm you will find more help in the [Tutorial](Tutorials) section. But we recommend you to start with this short and quick introduction.

# Requirements

- Unity Version 2019.4 (recommended)
- The HaRT_core package from our [github page](https://github.com/AndreZenner/hand-redirection-toolkit)
- The [Unity Steam VR Package](https://assetstore.unity.com/packages/tools/integration/steamvr-plugin-32647#content) and install the [Unity Steam VR Modules](https://valvesoftware.github.io/steamvr_unity_plugin/)
- Optional if used with Leap Motion: The [Unity Leap Modules](https://developer.leapmotion.com/unity) ([Additional help](https://leapmotion.github.io/UnityModules/index.html))

# Get Started with Our Test Scene

#### Import Package

- Create a new Unity project
- Import the HaRT_core Unity package: Asset->Import->CustomPackage -> HaRT_core

#### Set Up your project

- Since Unity is not able to import layers, create these five new layers in your project: <br>
  - Physical/Hand <br>
  - Physical/Object <br>
  - Virtual/Hand <br>
  - Virtual/Object <br>
  - Visualization <br>

![Layer Setup](uploads/GetStarted_LayerSetup.png "Layer Setup")

#### Open the Test Scene 

- Go to Plugins/ExampleScenes/ and open the GetStarted.unity <br>
![Scene selection](uploads/GetStarted_Scene.gif)

- **The Scene:** <br> 
   ![Screenshots](uploads/sceneOverview.PNG) <br>
   Here you can see a top-down view of the GetStarted scene. In general, white objects present physical objects and green objects the virtuals. Our body is represented as a white sphere. So, in this scenario, we have a physical cube in front of us and a slightly right-shifted virtual cube. We now want to reach with our virtual hand the virtual cube in the virtual world while we reach with our physical hand the physical cube in the real world.

- Make sure that the game view is on *Display 1* and hit *Play*

#### Redirect!

- You can now move your hand with the mouse while holding the left mouse button
    - Scroll with your mouse wheel while holding the left mouse button to move the hand upwards/downwards

- **Hit spacebar to start redirecting to the target**


#### Become Familiar

We recommend you to read over this Wiki to get an understanding of how the different components work together.
You can now continue with more [Tutorials](Tutorials) or try to play with some settings in this scene:

- Most settings can be customized/changed in the [Redirection Manager](Redirection Manager)
- You can add/change virtual and physical objects, see more in [Set Up the World](Set Up the World)
- Or test the current scene with your VR setup, for this, continue reading this page.

# Optional Setup

### Steam VR

The HaRT_core package includes all important files to run the toolkit with or without VR.

To use the toolkit in VR:

**Option 1:**

Use one of the VR example scenes as a starting point, for example `/ExampleScenes/VR/BlockIllusionExample_VR.unity`.

_Important: after starting the scene, please remember to switch the `Movement` option in the `Redirection Manager` to `VR` (instead of `Mouse`). Currently, this needs to be done each time you start the scene but we are working on a more elegant solution right now._

![VR selection](uploads/tutorial/tut_SelectVRMovement.gif)

**Option 2:**

To add VR support to a scene that already works without VR, perform the following steps:
- Open the scene
- Add SteamVR's `SteamVR/Prefabs/[CameraRig]` to the scene by dragging & dropping it into the hierarchy
- Navigate to the `Camera` in the `[CameraRig]` and deselect under `Culling Mask` both `Physical->Hand` and `Physical->Object` (unless you want to render physical objects in the VR view for debugging purposes).
-  Select the `Model` GameObjects under `Controller (right)` and `Controller (left)` in the `[CameraRig]` and set the `Shader` in the `SteamVR_Render_Model` component to `Standard` (instead of `None`; see also [here](https://github.com/AndreZenner/hand-redirection-toolkit/wiki/Common-Issues))
- Select the `RedirectionManager` (child of the `HaRT_core` GameObject) and set the `Tracked Hand` in the `Movement Controller` to the GameObject representing your tracked controller/hand (for example: `Controller (right)`)
- Save the scene
- Hit Play 
_Important: after starting the scene, please remember to switch the `Movement` option in the `Redirection Manager` to `VR` (instead of `Mouse`). Currently, this needs to be done each time you start the scene but we are working on a more elegant solution right now._
- Hit spacebar to activate the redirection if it is one of our example scenes
- Redirect in VR!

### Leap Motion

- Make sure you have finished the *Get Started* section above successfully
- Download and install the [Unity Leap Modules](https://developer.leapmotion.com/unity) ([Additional help](https://leapmotion.github.io/UnityModules/index.html))
- Import the `Core.unitypackage` that you downloaded from Leap
- Download the HaRT_Leap package from our [github page](https://github.com/AndreZenner/hand-redirection-toolkit)
- Import the hrt_Leap Unity package into your existent Unity project: Asset->Import->CustomPackage -> HaRT_Leap
- Go to /ExampleScenes/ and open the LeapMotionExample.unity
- Hit Play
- Go to the RedirectionManager and select Leap as Movement Option
![Leap selection](uploads/tutorial/tut_SelectLeapMovement.gif)


### Blink-Suppressed Hand Redirection (VR Example with SRAnipal)

- Make sure you have finished the Get Started and Steam VR section above successfully (Imported HaRT_core package and SteamVR Plugin from AssetStore)
- Install SRAnipalInstaller and download the SDK: Follow the instructions (https://developer.vive.com/resources/vive-sense/sdk/vive-eye-and-facial-tracking-sdk/) or download the files directly (https://forum.vive.com/topic/5642-sranipal-getting-started-steps/)
- Download the HaRT_VR_BlinkSuppressedHandRedirection package
- Import the HaRT_VR_BlinkSuppressedHandRedirection Unity package into your existent Unity project: Asset->Import->CustomPackage -> HaRT_VR_BlinkSuppressedHandRedirection


Now you can either:
- Run the example scene at Assets -> Example Scenes -> VR -> BlinkSuppressedHandRedirection
- Add the BodyWarping_Zenner_Regitz_Krueger_BSHR Prefab to your scene. Make the following changes to the BlinkDetection Script in the Inspector: Select a camera (e.g. HaRT_VR -> [CameraRig] -> Camera) and a virtual hand (e.g. HaRT_VR -> Player -> VirtualHand -> SimulatedHand -> hands:r_hand_world -> hands:b_r_hand)

For further options and settings please see the tooltips on the blink-related scripts (e.g. `BlinkDetector.cs` and the redirection script).