### When I import SteamVR, the VR controllers are rendered in pink/mangenta

**Problem:**

When importing the SteamVR Unity package into this repository's Unity project, or into your own Unity project that uses HaRT, it might happen that the VR controllers are rendered in pink/mangenta.

![Image of the pink VR controller](uploads/pink-vr-controller.jpg)


**Solution:**

To fix this issue, simply locate the `Model` GameObjects of the controllers in the `[CameraRig]` hierarchy:

![The Model GameObject in the hierarchy](uploads/vr-controller-model.jpg)

Now add the shader `Standard` (instead of `None`) as shown below. 

![Adding the shader to the VR controller model](uploads/vr-controller-shader.jpg)

Save your changes and re-start the scene. The controller should render correctly now.

![The correctly displayed VR controller](uploads/fixed-vr-controller.jpg)


### When cloning the project the HaRT_core/ HaRT_Leap prefab is missing components

**Problem:**  

The `HaRT_core prefab` cannot find the *TargetCollisionManager script* which should be attached to each fingertip of the realHand (*missing mono script*).  
Furthermore it cannot find the *ResetPosition prefab* (*missing prefab*).  

![error-message-of-HaRT-prefabs](https://github.com/AndreZenner/hand-redirection-toolkit/blob/master/pics/git-prefab-errors.PNG)  


**Solution:**  
1. Go to the **Player prefab** which is in the HaRT_core prefab. Then go to the last child of each *realHand fingertip*. Then drag the *TargetCollisionManager script onto the missing mono script* field. (Hint: When pressing STRG you can mark all fingertips at once)  
![Player-fingertips](https://github.com/AndreZenner/hand-redirection-toolkit/blob/master/pics/Player-prefab-fingertips.PNG)  
![Player-missing-monoscript](https://github.com/AndreZenner/hand-redirection-toolkit/blob/master/pics/missing-mono-script.PNG)  

2. Go to the **HaRT_core prefab** and *delete the missing ResetPosition prefab*. Afterwards, drag the *new ResetPosition prefab* into the prefab again.  
![HaRT_core-missing-prefab](https://github.com/AndreZenner/hand-redirection-toolkit/blob/master/pics/missing-prefab.PNG)  
![HaRT_core-fixed-prefab](https://github.com/AndreZenner/hand-redirection-toolkit/blob/master/pics/fixed-prefab.PNG)  

 
When fixing the `HaRT_Leap` you can proceed as described in the *solution above*. (Note: The HaRT_Leap does not have a Player prefab - therefore the fingertip adjustments have to be done inside the HaRT_Leap prefab)



### When adding the packages, the VR scenes do not show the real/ virtual view correctly.

**Problem:**  

When adding the packages the layer sortings get lost. Therefore some gameObjects do not have the correct layer anymore.  

**Solution:**  

1. Go into the `Physical Cube` prefab and select the `Physical Object` layer.  

2. Go into the `Player` prefab. Go to the `Real Hand` / `Virtual Hand` and select the *Physical Hand* / *Virtual Hand* Layer.   
Then press *yes* to apply it to *all children*.  
![Real-hand-inspector-layer](https://github.com/AndreZenner/hand-redirection-toolkit/blob/master/pics/package-layer.PNG)  
![appl-to-all-children](https://github.com/AndreZenner/hand-redirection-toolkit/blob/master/pics/change-children.PNG)  

3. Go to the `Real Camera` / `Virtual Camera` (child of corresponding hand). Open the prefab, *check the physical elements and uncheck the virtual & visualization elements* / *uncheck the physical & visualization elements and check the virtual elements*.  
![culling-mask-camera](https://github.com/AndreZenner/hand-redirection-toolkit/blob/master/pics/camera-cullingmask.PNG)



