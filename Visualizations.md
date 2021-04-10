The visualization features are intended to support the developers during development and testing. The toolkit provides real-time visualizations to support developers, each of which can be individually switched on and off in the **Visualization Manager**.

The Visualization Manager can be found in the *HaRT_core* prefab, as a child of the *Redirection Manager*.

![Visualization Manager Editor Overview](uploads/visualizationManager.PNG)

## Hand Trajectories

Trajectory Renderings display the path travelled by the real and virtual hands in the 3D scene for visual comparison. By default, the path of the last five seconds is displayed, but this can be modified in the settings of the *Trail Renderer* component on each hand.

![Visualization: Hand Trajectories](uploads/handTrajectories.gif)

## Real Virtual Object Connection

Each virtual object that is used for targeting purposes has a matching physical counterpart.  But one physical object can have many virtual counterparts. To keep track of these mappings, a connection line visualizes them. They are shown during Edit and Play mode in Unity as well as they are visual in the scene view, see Figure 3.6. This feature allows users to keep an overview about which objects are connected to each other as well as if there is one object that is still missing a connection.

![Visualization: Real Virtual Object Connection](uploads/realVirtualConnection.gif)

If there are multiple connections for one object (e.g., in the Interpolation approach), Gizmos highlight all connections. A tuques sphere indicates no offset, a blue sphere the virtual position and a yellow sphere the real position.

![Visualization: Real Virtual Object Connection](uploads/connectionInterpolation.PNG)

## Redirection Thresholds

Applying **Body Warping** hand redirection techniques result in offsets between the virtual and the physical environment. This is possible because visual feedback often dominates the human senses. There exist certain degrees until this redirection can go completely unnoticed, degrees where they are just discovered or even degrees until a redirection is tolerated. These angles are referred to as thresholds. On each Body Warping technique, these thresholds can be adjusted. They are split up into three dimensions: horizontal, vertical and gain-based.

![Visualization: Redirection Thresholds](uploads/thresholdsEditor.png)

If an object is selected as the next target or selected in the hierarchy a red or green line indicates if this object is placed within the threshold. This can especially be practical while creating redirection scenarios. Developers get feedback if their redirection, which is selected for a specific object, can be accomplished within the threshold or it may need further adjustments. It also works during edit and play mode.

![Visualization: Redirection Thresholds](uploads/thresholds.gif)

## Info Box

An Info Box rendered in the Play view in Unity summarizes the current status of redirections at runtime. Currently, only information about *Body Warping* techniques is displayed. 

![Visualization: Redirection Thresholds](uploads/infoBox.PNG)
