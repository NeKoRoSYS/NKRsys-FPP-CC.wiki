# Documentation

<br>

## Environment
- <details><summary> class `MaterialManager` </summary>

  - `Instance`: A singleton which makes it easy to access during runtime without caching it into the scripts.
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
- class `SaveManager`
- class `UISettings`
  - class `SettingsData`
<br>

## Input Management
- package `Unity's New Input Management`
- class `PlayerInput`
### NeKoRoSYS Mobile Input Handling
- class `EnhancedTouchInitializer`
- class `ControlButton`
- class `ControlPad`
### [Modified] Joystick Pack by Fenerax Studios
- class `Joystick` Base
- class `DynamicJoystick`
- class `FloatingJoystick`
- class `VariableJoystick`
- EditorGUI

<br>

## Player
- class `PlayerManager`
- class `PlayerMovement`
  - class `MoveData`
  - interface `MovementState`
- class `PlayerAudio`

<br>

## Camera
- class `CameraManager`
- class `CameraController`