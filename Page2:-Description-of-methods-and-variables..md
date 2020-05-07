[Page1:-General-description.-Installation.-Use.](https://github.com/filln/UE4-TransformActorsPlugin/wiki/Page1:-General-description.-Installation.-Use.)

# Description of methods and variables

All methods of the plugin component are grouped into two groups: General and Basic. General methods are the main methods, which consist of methods of the Basic group. General methods play the main role in the plugin and are called, for example, by pressing keys. All methods are available in Blueprints. So you can make your own logic of plug-in's work from methods of Basic group within certain limits. For example, you can control how GameAndUI mode is turned on when the mouse cursor appears, or you can programmatically select an actor to transform. However, it's also possible to break everything.

Some General methods:
![GeneralMethods](https://user-images.githubusercontent.com/40821615/79076168-a2061100-7d00-11ea-85a7-806eba56c90e.jpg)

Methods of interface and delegates:
![InterfacesMethodsAndDelegates](https://user-images.githubusercontent.com/40821615/79076189-dd084480-7d00-11ea-83f4-1db31f18b280.jpg)

In general, all available methods and variables can be viewed in the Palette tab:
![Palette](https://user-images.githubusercontent.com/40821615/79076260-60299a80-7d01-11ea-9a8e-d43957949c15.jpg)

Variables are available in the Getters and Setters groups.