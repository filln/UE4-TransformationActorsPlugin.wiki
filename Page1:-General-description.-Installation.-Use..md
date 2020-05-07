# A general description. Installation. Usage. 
## Short description.
The plugin is intended to transform (move, rotate, scale) the actors in the game. Transformations are controlled by the player. Transformation parameters depend mainly on the coordinates of the mouse cursor and the value of keys on the keyboard, ie control is performed by the mouse cursor and (or) the keyboard.

Moving is possible both in the screen plane (with the mouse cursor) and in depth (as a variant of the mouse wheel). As the character can move at transformations, it can "carry" an object with itself. When you control the keyboard you use a custom SceneComponent for axes of movement.

Rotation is possible in four variants: Pitch and Yaw, Roll, Pitch, Yaw for mouse cursor and Yaw, Roll, Pitch for keyboard. You can specify SceneComponent, from which axes of rotation will be taken. For example, the character's camera. If the component is not set, then the character's axes will be used.

Scaling is performed simultaneously in three axes when controlling the mouse cursor and selectively when controlling the keyboard.

The plugin has a built-in TransformActorInterface and dispatchers. They are triggered in four events: selection of the transformation mode and exit the mode, the beginning of the actor control and the end of the control.

**The only actors that inherited (or implemented in the class settings in Blueprints) from the TransformActorInterface will be transformed**

The following control steps are used:

1. The type of transformation is selected. This can be done, for example, with a keyboard or a widget.
2. Selects the actor to be transformed. This is done by clicking on the actor. In this case, the interface method for the selected and previous actors is triggered.
If you click on the selected actor and move the cursor without releasing the mouse button, the transformation is performed. 
3. At that the delegate and the interface method will be triggered.
If you click on the other actor, see step 2. 
4. If you release the mouse button, the delegate and the interface method will be triggered. 
5. Switching the transformation mode off. The delegate and the interface method are triggered. 

When controlling the keyboard:
1. Set PlayerController and PlayerPawn, select the GameAndUI mode to activate the mouse cursor.
2. 2. The mouse cursor is the actor, tested on the interface, memorized. The corresponding interface methods and dispatchers are called up. 
3. The keys are used to perform transformations.
4. 4. Shutdown: Select the GameOnly mode, zero the variables, and call the appropriate dispatchers and interface methods.
If desired, you can select the actor without the mouse cursor in some other way. Combinations of Basic Group methods allow this.

## Installation.
When installing from Marketplace, select the version of Unreal Engine.

When installing manually, go to [Releases] (https://github.com/filln/UE4-TransformActorsPlugin/releases), download the archive for your version of UE. Place the contents of the archive in the **YourProject/Plugins** folder. If the **Plugins** folder is missing, create it. Run the editor. 

Open your Character or Pawn, add "**Add Component**" via menu "**Transformation Actors**":

![AddComponent](https://user-images.githubusercontent.com/40821615/79073957-35841580-7cf2-11ea-8054-5c6b469b2cc1.jpg)

## Use.
See the finished project (34 Mb), in which you can see and try this plugin:
[UE422_TransformExamp.zip](https://github.com/filln/UE4-TransformActorsPlugin/releases/download/1.0/UE422_TransformExamp.zip).

After adding a component, you need to assign events to the main methods. For example, the keys of the keyboard:
![KeyboardInput](https://user-images.githubusercontent.com/40821615/79074574-e17b3000-7cf5-11ea-8b38-3d711dcd8ea9.jpg)

You can define the component from which the rotational axes will be taken:
![BeginPlay](https://user-images.githubusercontent.com/40821615/79074617-1ab3a000-7cf6-11ea-8789-e16b2c74ef7e.jpg)

You can lock the camera rotation with the mouse while transforming. This may be more convenient:
![CharacterMouseInput](https://user-images.githubusercontent.com/40821615/79074664-5d757800-7cf6-11ea-813a-f7e8d583d167.jpg)

For full work with actors you need to add them TransformActorInterface and define the interface methods:
![AddInterface](https://user-images.githubusercontent.com/40821615/79074813-1936a780-7cf7-11ea-98df-6ba9d9f3324c.jpg)
![SetInterfaceEvents](https://user-images.githubusercontent.com/40821615/79074840-4420fb80-7cf7-11ea-8dc5-e01645c7f368.jpg)

It is possible to assign delegates, but so far I have not found any use for them. I hope you can use them.

All plugin component methods are divided into two groups: General and Basic. General methods are the main methods, which consist of methods of the Basic group. General methods play the main role in plugin's work and are called, for example, by pressing keys. 
All methods are available in Blueprints. So you can make your own logic of plug-in's work from methods of Basic group within certain bounds. For example, you can control how GameAndUI mode is turned on when the mouse cursor appears, or you can programmatically select an actor to transform. However, it's also possible to break everything.

[Page2:-Description-of-methods-and-variables.](https://github.com/filln/UE4-TransformActorsPlugin/wiki/Page2:-Description-of-methods-and-variables.)