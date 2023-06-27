# Documentation

<br>

## Environment
- <details><summary>MaterialManager</summary>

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