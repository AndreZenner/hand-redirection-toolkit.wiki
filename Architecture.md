HaRT can be divided into three main components:

![ComponentOverview](uploads/Klassenuebersicht_grob.png "ComponentOverview")

1. *Hand Redirection Component* - includes the implementation of different Hand Redirection algorithms as well as the required classes, data structures and Hand Redirection management logic.

2. *Movement Component* - integrates common VR SDKs and implements a script to use mouse and keyboard to move the real hand when no VR system is available.

3. *Analysis Component* - contains various visualization features and a logging functionality.

## Hand Redirection Component

The *Hand Redirection Component* contains all main functionalities and logic that is required to deploy or test hand redirection. This mainly includes the **Redirection Manager** class, which controls all processes. The **Redirection Object** class that represents all virtual objects that can be interacted with and the **Redirection Technique** holds the logic for all hand redirection algorithms. A detailed Sequence Diagram that describes the flow of redirection can be found after the explanation of the three main components.

### Redirection Manager

The *Redirection Manager* is the heart of the toolkit. Using the Unity Inspector interface central parameters and settings can be applied (e.g., defining which objects in the scene below to the real, and which to the virtual world).<br>
Each redirection gets started and ended by the *Redirection Manager* as well. A default redirection technique (which is every time used if not a specific technique is selected for a specific object) can be set here. To trigger custom application code in response to the redirection, custom event callbacks can be registered that will be triggered (on the start/end of redirection as well as if the virtual hand reaches the virtual target).

### Redirection Object

Each mapping of a virtual to a real object is represented by a *Redirection Object*. This script gets applied to the virtual object, in the Unity Inspector, that is to be mapped. The script holds a set of references to *Virtual-To-Real Connection* objects in the scene, each representing an individual mapping of a physical location to a virtual location.

### Redirection Technique

The *Hand Redirection Techniques* are implemented as individual scripts. For more information on the intern inheritance structure, please visit the corresponding [Wiki Page](Redirection-Techniques).

### The flow of a Redirection

![Architecture](uploads/FlowChartToolkit.png "Architecture")

## Movement Component

The *Movement Component* handles the user's motion input. The toolkit is designed to work with the widely-used SteamVR platform, supporting HTC Vive and Oculus Rift (see more information on [Compability](Compatibility)). Additionally, the user's hands can be tracked with Leap Motion. <br>
The toolkit can also simulate all user's movement by using only a mouse and keyboard as an input device. This simulation can be practical for quick testing or while creating novel Hand Redirection concepts. The manual movement input overview can be found below.

![Movement](uploads/hart_movement.PNG "Movement")

## Analysis Component

The *Analysis Component* implements additional functionality that aims to lower the barrier to understanding, evaluating,
and debugging HR techniques and scenes. The toolkits logging functionality is described in the [Logging](Logging) section of the wiki and a detailed overview of all [Visualization Features](Visualizations) is given on its corresponding Wiki page.
