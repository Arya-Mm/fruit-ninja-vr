# Fruit Slicer VR

A VR fruit-slicing game in Unity. Swing a sword through fruit launched into the air. Each slice really cuts the mesh into two pieces along the blade's plane, and you race a countdown to the highest score.

## Gameplay

- Fruit is launched from a spawner with a random spread and spin.
- Slicing scores by fruit:

  | Target | Points |
  |---|---|
  | Carrot | +20 |
  | Banana | +10 |
  | Tomato, pineapple | +5 |
  | Bomb | −40 and an explosion |

- A timer counts down. When it hits zero the game is over, and you slice the game-over sign to play again.

## How the slicing works

On collision, `Swordcute.cs` cuts the hit object's mesh along the plane of the blade (position plus the blade's right vector), caps the open faces with a material, and plays a cutting sound. The loose half gets a Rigidbody so it falls away, and it's removed after a second. Pieces are tagged once cut so they can't be sliced again in a loop.

| Script | Role |
|---|---|
| `Assets/Script/fruitspawn.cs` | Spawning, score, timer, game over and restart |
| `Assets/Script/Swordcute.cs` | Mesh cutting, scoring and sound on each hit |
| `Assets/Script/Bomb.cs` | Bomb explosion effect |
| `Assets/Script/fruitdissappear.cs` | Cleans up fruit that falls out of play |

Main scene: `Assets/Scenes/TEWCPL_Scene 1.unity`.

## Run it

1. Open the project in **Unity 2022.3 LTS** (built with 2022.3.62f3).
2. Install **XR Interaction Toolkit 2.5.4** and **TextMeshPro** from the Package Manager.
3. Open the main scene and press Play with a headset connected, or use the XR Device Simulator.

## Third-party assets

Mesh cutting uses the BLINDED_AM_ME `MeshCut` utility. Animations use DOTween, and the trails use XWeaponTrail. Models, sounds and effects come from their respective asset packs in `Assets/`.

## Stack

Unity 2022.3, C#, XR Interaction Toolkit, TextMeshPro.
