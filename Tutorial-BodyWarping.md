# How to setup a Body-/World Warping Redirection Scenario

The setup for both redirection techniques is the same and only differ in the selected *Redirection Technique*. In the following, the setup of a *Body Warping Redirection* will be explained in more detail.

Our example scene has three turquoise virtual cubes that we want to map to one white physical cube.

![BodyWarping Initial Situation](uploads/tutorial/tutorialBodyWarping.PNG)

For this, a connection between each virtual and the physical cube is created. This process can be seen in the video below. Each step that is introduced in the video is explained in more detail below the video, for further help.

### Tutorial Video: 

[![Interpolation Tutorial](uploads/tutorial/tutWarpingYT.png))](https://www.youtube.com/watch?v=rjB7ODlGSHc )

This image will redirect you to the tutorial video on Youtube.

### Detail Explanation of the steps

1. Drag and Drop the **HaRT_core prefab** into the hierarchy. It can be found in the *Assets/Prefabs/* folder.
2. Setup all virtual objects that will be used for the redirection. For each object:

    2.1. Attach the **RedirectionObject.cs** script to the virtual object in your unity scene.

    2.2. Drag and Drop the **VirtualToRealConnection prefab** onto the virtual object to place it as a child object. It stores the position information of the virtual and real connection.

    2.3. Open the **VirtualToRealConnection** that you have placed. Drag & Drop the transform of the **Real Physical Cube** onto the public field **Real Position** in the inspector.

    2.4. Select the **VirtualToRealConnection** object you have placed in the scene and assign it to the **RedirectionObject Positions field** on your virtual object.

    2.5. Repeat it for all virtual objects.

3. Add a **Body Warping (or World Warping) Redirection Technique**, drag and drop it from the Prefabs folder into the hierarchy.

4. Setup the **RedirectionManager**, it is a child object of the HaRT_core prefab that is already in your scene. 

    4.1. Add the **virtual world** to the virtual world public field.

    4.2. Place all virtual objects into the **AllRedirectedPrefabs Array**.

    4.3. Add the **RedirectionTechnique** on the default redirection technique field.

5. Hit play to start the redirection! To select a new target, hit the **spacebar**.
