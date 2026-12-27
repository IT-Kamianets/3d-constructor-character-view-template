# IT-Kamianets 3D Engine: Character View Constructor Template

`3d-constructor-character-view-template` is the starter Unity project for the **Character View** constructor (first- and third-person games) of the **IT-Kamianets 3D Engine**.

It provides a ready project structure and package list.

### Logic

A new game starts from this template, not from an empty project.

The template already includes the engine packages, `3d-unity-character`, `3d-constructor-character-view-camera`, and `3d-constructor-character-view-controls`, so the team writes only what makes the game unique: rules, levels, and art.

It holds no game code. Everything that moves the player lives in the packages, so a game gets fixes by updating package versions instead of copying code.

### Status

Version 0.1: Unity 6000.7, URP.

* `Packages/manifest.json`: `3d-unity-core`, `3d-unity-input`, `3d-unity-character`, `3d-constructor-character-view-camera`, `3d-constructor-character-view-controls` from GitHub (every `com.itkamianets.*` package is listed, since Unity does not resolve git dependencies of git packages)
* `Assets/Scenes/Playground.unity` (the build scene): a test level with steps, a walkable 30° ramp, a 60° ramp that slides, a low tunnel to crouch through, a wall for third-person camera collision, a crate and a platform to jump on
* `Assets/Prefabs/Player.prefab`: `CharacterController` + `CharacterMotor` + `CharacterViewControls`, a capsule body and a nose showing the facing; the main camera has `CharacterViewCamera`
* Input comes only from `3d-unity-input`; there is no project-wide `.inputactions` asset
* Player setting Run In Background is on

The same scene and prefab run in `temnorid-arena`, where they were checked in Play mode.

The project cannot resolve its packages until `3d-unity-input`, `3d-unity-character`, `3d-constructor-character-view-camera`, and `3d-constructor-character-view-controls` are pushed to GitHub, with their `.meta` files: the scene and prefab find the scripts by those files' GUIDs.

### Controls

| Action | Keyboard and mouse | Gamepad |
|---|---|---|
| Move | WASD | Left stick |
| Look | Mouse | Right stick |
| Jump | Space | A |
| Sprint | Shift | Left stick click (toggles) |
| Crouch | Ctrl | B |
| First / third person | V | Right stick click |
| Aim (third person) | Hold right mouse | Hold left trigger |

### Setup

1. Copy this repository into a new folder named after the game (or use it as a GitHub template repository) and remove its `.git` folder.
2. Open the folder with Unity 6000.7 (Unity Hub → Add → Add project from disk).
3. Rename the game in Project Settings → Player: Company Name, Product Name, and the Android/Standalone package identifier (`com.itkamianets.charactergame`).
4. Press Play in `Playground` to check the controls.
5. Pin package versions for a stable game: append `#v0.1.0` (a git tag) to each `com.itkamianets.*` URL in `Packages/manifest.json`.
6. Add game packages next to the engine ones (for example `<game>-core`, `<game>-maps`), and build levels and the player's look on top of `Player.prefab`.

### Roadmap

* Project structure
* Package list
* Starter scene
* Character prefab
* Camera and movement setup
* Input setup
* Project settings
* Setup guide
* Pinned package versions (after the first tagged release)
* Pause menu and settings screen
* Unity Hub template package (`unity templates pack`)
* Stable v1 template
