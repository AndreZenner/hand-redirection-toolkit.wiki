### 1. Virtual object and the physical object representation are both in the scene

![](uploads/tutorial/tutInterpolation1.PNG)

### 2. Import HaRT_core package to the scene


### 3. Set-up the Redirection Object
- [ ] Select the Virtual Object you want to use for the Redirection
- [ ] Add the RedirectionObject.cs component

![](uploads/tutorial/tut_InterpolationAddRedirectionObject.gif)

- [ ] For (at least) each edge or region of intrest, add a VirtualToRealConnection

  - [ ] Place the VirtualToRealConnection Prefab from the Prefabs folder as child to the virtual object

  - [ ] Set the transform of the RealToVirtualConnection to the virtual position

  - [ ] Set the transform of the RealPosition child to the corresponding physical position

  ![](uploads/tutorial/tut_InterpolationAddOneConnection.gif)

  - [ ] Repeat it for all edges

  ![](uploads/tutorial/tut_InterpolationAddAllConnection.gif)

- [ ] Additionaly to the defined offset, no offset points have to be defined. They have to be placed around the virtual and real Redirection Object

  ![](uploads/tutorial/tut_InterpolationAddNoOffsets.gif)

- [ ] Add all positions to the Redirection Object

  ![](uploads/tutorial/tut_InterpolationAddAllPositions.gif)

### 4. Add Redirection Technique

![](uploads/tutorial/tut_InterpolationAddRedirectionTechnique.gif)


### 5. Set up Redirection Manager

![](uploads/tutorial/tut_InterpolationRM.PNG)

### 6. Redirect!