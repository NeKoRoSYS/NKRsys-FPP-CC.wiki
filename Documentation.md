### What is this?
It's a list of all the scripts that are a part of the NeKoRoSYS First Person Perspective Character Controller framework. It's not just a list of scripts though, for all these scripts also have sub-lists of information regarding their variables and methods.

<br>

## Prefabs and GameObjects
- Canvas
  - Settings UI and functionality ([`SaveManager`](#User-Interface), [`UISettings`](#User-Interface))
  - Mobile gameplay UI ([`ControlButton`](#NeKoRoSYS-Mobile-Input-Handling), [`ControlPad`](#NeKoRoSYS-Mobile-Input-Handling), [`VariableJoystick`](#Modified-Joystick-Pack-By-Fenerax-Studios))
- Managers
  - InputManager ([`PlayerInput`](#Input-Management))
  - MaterialManager ([`MaterialManager`](#Environment))
  - EventSystem
- Player ([`PlayerManager`](#Player), [`PlayerMovement`](#Player), [`PlayerAudio`](#Player))
  - Head
  - Orientation
- PlayerCams ([`CameraManager`](#Camera), [`CameraController`](#Camera))
  - Camera

<br>

## Environment
- <details><summary>MaterialManager</summary>

  - <a href="https://bit.ly/nkrsysfppcc-materialmanager" target="blank"> **Implementation** </a>
  - <details><summary>Variables</summary>

    - static class `Instance`: A singleton which makes it easy to access during runtime without caching the class reference into the scripts.
    - String[] `materialTags`: An array of tags that help indicate what material is an object with a given tag supposed to have.

    </details>

  - <details><summary>Initialization</summary>

    - void `Awake()`: Initializes the `Instance` singleton.

    </details>

  - Example Usage:
  ```cs
  materialTags[0] = "Grass";
  if (gameObject.tag == MaterialManager.Instance.materialTags[0]) DoGrassStuff();
  ```
  - `MaterialManager` is used in: (`GameObject`)[`Managers/MaterialManager`](#Prefabs-and-GameObjects) and [`PlayerAudio`](#Player).

  <br>

  *Why make a class to list tags when we can just compare tags directly?* `PlayerAudio`'s material detection system for footsteps (props to Termi for helping me with this!!) uses the `System.Array.IndexOf()` method to quickly iterate through tags that are only for defining materials. This means that we can avoid long if-else statements, and we don't have to manually specify which material tag to compare our gameObject's tag with.

</details>

<br>

## User Interface
**Warning** - This save and load system is not production-ready! Please replace it with a more modular system that you probably already have. I only made these for the sake of prototyping.
- <details><summary>SaveManager</summary>

  - [**Implementation**](https://github.com/NeKoRoSYS/NKRsys-FPP-CC/tree/main/Assets/Project/Runtime/Scripts/SaveManager.cs)

  - <details><summary>Variables</summary>

    - static readonly string `path`: The path in which the Binary save file is stored.
    - static readonly string `json`: A variant of `path`, stores the JSON save file on the same path.

    </details>

  - <details><summary>Saving</summary>

    - static void `SaveSettings(UISettings uISettings)`: Saves the data from the `UISettings` class using `BinaryWriter`.
    - static void `SaveSettingsJson(UISettings uISettings)`: A variant of `SaveSettings()`. Saves the data from the `UISettings` class using `JSONUtility`.

    </details>

  - <details><summary>Loading</summary>

    - static `SettingsData LoadSettings()`: Loads the data for the `UISettings` class if Binary save file exists, otherwise it returns default values.
    - static `SettingsData LoadSettingsJson()`: A variant of `LoadSettings()`. Loads the data for the `UISettings` class if JSON save file exists, otherwise it returns default values.

    </details>

  - (`UISettings`) Example Usage:
  ```cs
  SaveManager.SaveSettings(this);
  SettingsData settingsData = SaveManager.LoadSettings();
  ```
  - `SaveManager` is used in: (`GameObject`)[`Canvas/Settings UI and functionality`](#Prefabs-and-GameObjects) and [`UISettings`](#User-Interface).

</details>

- <details><summary>UISettings</summary>

  - [**Implementation**](https://github.com/NeKoRoSYS/NKRsys-FPP-CC/tree/main/Assets/Project/Runtime/Scripts/Player/UISettings.cs)

  - <details><summary>Variables</summary>

    - static readonly string `path`: The path in which the Binary save file is stored.
    - static readonly string `json`: A variant of `path`, stores the JSON save file on the same path.

    </details>

  - <details><summary>Initialization</summary>

    - void `Awake()`: Initializes the `Instance` singleton, disables the ability to interact with the save button, and creates new arrays for toggles and sliders.
    - IEnumerator `Start()`: Waits until `playerManager` is no longer null so that it can assign references and load the settings data.
    - void `InitializePlayerData()`: Assigns the values of UI elements to variables after successfully loading save file data.

    </details>

  - <details><summary>Events and Callbacks</summary>

    - void `OnEnable()`: Subscribes to UnityEvents.
    - void `OnDisable()`: Unsubscribes to UnityEvents.
    - void `FrameRateCallback()`: Gets called if user attempts to change framerate.
    - void `JoystickCallback()`: Gets called if user attempts to change joystick type.
    - void `ButtonCallback()`: Gets called if any of the buttons are pressed.
    - void `ToggleCallback()`: Gets called if any of the toggles are changed.
    - void `SliderCallback()`: Gets called if any of the slider values are modified.

    </details>

  - <details><summary>Saving</summary>

    - void `SaveSettingsData()`: Gets called when the save button is pressed.

    </details>

  - <details><summary>Loading</summary>

    - void `ResetSettingsData(bool reset)`: Resets save file data by feeding the `LoadSettingsData()` Coroutine's `reset` parameter with `true`.
    - IEnumerator `LoadSettingsData(bool reset)`: Attempts to load the existing `SettingsData` save file, then assign all the data to the values of the UI elements.

    </details>

  - <details><summary>SettingsData</summary>

    - Variables: All of the variables in SettingsData are the same as the variables in UISettings. However, toggles and sliders are changed into bools and float values respectively.
    - static `SettingsData FromDefault()`: Returns hardcoded default values for the settings to load, only used if user wants to reset settings or when the save and load system cannot find the save file.
    - static `SettingsData FromSettings(UISettings uISettings)`: Returns the modified values to the save and load system so that it knows what to save.

    </details>

  -  Example Usage: *You're not really supposed call it via code, just use the UI Canvas to call whatever's inside.*
  - `UISettings` is used in: [`SaveManager`](#User-Interface) and [`PlayerManager`](#Player).

</details>

<br>

## Input Management
- <details><summary>PlayerInput</summary>

  - [**Implementation**](https://github.com/NeKoRoSYS/NKRsys-FPP-CC/blob/main/Assets/Project/Runtime/Scripts/Player/PlayerInput.cs)

  - <details><summary>Variables</summary>

    - `VariableJoystick joystick`: Assigned from `UISettings` through `PlayerManager`.
    - static class `Instance`: A singleton which makes it easy to access during runtime without caching the class reference into the scripts.
    - `PlayerInputActions playerInputActions`: C# class auto-generated by Unity's New Input System.
    - `InputAction MoveAction`: Controls for moving.
    - `InputAction LookAction`: Controls for looking.
    - `InputAction JumpAction`: Controls for jumping.
    - `InputAction CrouchAction`: Controls for crouching.
    - `InputAction SprintAction`: Controls for sprinting.

    </details>

  - <details><summary>Initialization</summary>

    - void `Awake()`: Initializes the `Instance` singleton and creates a new instance of `playerInputActions`, then assigns all the listed `InputAction`s.

    </details>

  - <details><summary>Events</summary>

    - void `OnEnable()`: Enables the instance of `playerInputActions`.
    - void `OnDisable()`: Disables the instance of `playerInputActions`.

    </details>

  - Example Usage:
  ```cs
  Vector2 moveInput = PlayerInput.Instance.MoveAction.ReadValue<Vector2>().normalized;
  playerManager.GetCharacterController().Move(new Vector3(moveInput.x, 0f, moveInput.y) * Time.deltaTime);
  ```
  - `PlayerInput` is used in: [`PlayerManager`](#Player), [`PlayerMovement`](#Player), and [`CameraController`](#Camera)

</details>

### NeKoRoSYS Mobile Input Handling
I made this specifically for the Input System package.
- EnhancedTouchInitializer
- ControlButton
- ControlPad
### [Modified] Joystick Pack by Fenerax Studios
- Joystick Base
- VariableJoystick
- VariableJoystick EditorGUI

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