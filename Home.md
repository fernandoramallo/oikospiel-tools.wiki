![](https://raw.githubusercontent.com/wiki/fernandoramallo/oikospiel-tools/img/oikospiel1.png)

## Oikospiel Tools
Playful tools for playful making!

## Demo

Play a [web demo here](https://s3.amazonaws.com/fernandoramallo.public/Oikos/oikostools/tutorial/index.html).

## How to use

This package includes components for Unity 5.5+ that let you create complex interactions with a visual interface, no programming required.

### Download and Examples

1. Download the repository, or the .unitypackage file and add it to your project.
1. Check out the Examples folder, play through them and check out how they're made

### _SCENE prefab

To start, drop the _SCENE prefab in OikOS Tools/Prefabs into your scene. This will add a first/third person character that can walk around your scene, and set everything up so you can use the trigger components.

### Trigger

The core part of this package is the **Trigger** component, you can add to an object using the Add Component menu. This lets you change things in the game based on certain conditions, using the Unity editor interface to set everything up.

![](https://raw.githubusercontent.com/wiki/fernandoramallo/oikospiel-tools/img/trigger.png)

In the trigger component's interface you choose ***When*** the trigger is activated (e.g. when the player touches it, when the scene loads), and which ***Actions*** are performed when the trigger is activated (e.g. play a sound, activate an object).
![](https://raw.githubusercontent.com/wiki/fernandoramallo/oikospiel-tools/img/trigger_when.png)

The most powerful ***Action*** is **change a value**. This lets you point to **any object in your scene**, choose **any value in any of its components** and change that value to the one you want, across a certain time. For example "When the user presses the mouse, change the camera's field of view." You can also set a ***Duration*** so the change happens gradually, and use a curve to make custom easing. 
![](https://raw.githubusercontent.com/wiki/fernandoramallo/oikospiel-tools/img/trigger_changevalue.png)

## Make a whole game

1. In the Build Settings, set up the "Title Screen" scene as the first one to start the game there.
1. Open the "Title Screen" scene and set up the **Main Menu** component's first scene to the first scene in your game.
1. Make a few scenes! Make sure they have the _SCENE prefab and a Trigger that links to the next scene.

Your game will now have a Title screen, a Pause menu, the players' progress will be saved and you can send your game to festivals and become indie-famous!