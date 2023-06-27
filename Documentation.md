# Documentation
### What is this?
It's a list of all the scripts that are a part of the NeKoRoSYS First Person Perspective Character Controller framework. It's not just a list of scripts though, for all these scripts also have sub-lists of information regarding their variables and methods.

<br>

## Environment
### - <details><summary>MaterialManager</summary>

  - <a href="https://bit.ly/nkrsysfppcc-materialmanager" target="blank"> **Implementation** </a>
  - `Instance`: A singleton which makes it easy to access during runtime without caching the class reference into the scripts.
  - `materialTags[]`: An array of tags that help indicate what material is an object with a given tag supposed to have.
  - `Awake()`: Initializes the `Instance` singleton.
  - Usage:
  ```cs
  materialTag[0] = "Grass";
  if (gameObject.tag == MaterialManager.Instance.materialTag[0]) DoGrassStuff();
  ```
  - Classes that use `MaterialManager`: [`PlayerAudio`](#Player)

</details>
<br>

## User Interface
**Warning** - This save system is not production-ready! Please replace it with a more modular system that you probably already have. I only made these for the sake of prototyping.
- SaveManager
- UISettings
  - SettingsData

<br>

## Input Management
- Unity's New Input Management
- PlayerInput
### NeKoRoSYS Mobile Input Handling
- EnhancedTouchInitializer
- ControlButton
- ControlPad
### [Modified] Joystick Pack by Fenerax Studios
- Joystick Base
- DynamicJoystick
- FloatingJoystick
- VariableJoystick
- EditorGUI

<br>

## Player
- PlayerManager
- PlayerMovement
  - MoveData
  - Movement States
- PlayerAudio

<br>

## Camera
- CameraManager
- CameraController