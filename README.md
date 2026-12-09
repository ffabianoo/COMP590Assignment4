# COMP590Assignment4

# COMP 590 Assignment 4: Build and Deploy to the Quest

**Headset:** Meta Quest 3
**Built on:** macOS, Unity 6.5 (6000.5.9f1), Universal 3D (URP), Meta XR All-in-One SDK v210

## Video
[Watch the demo on YouTube] (https://youtu.be/i3sRKol2DDU?si=r_4khdY1_vGE_ZKd)

## What it does
A VR scene running on the Quest 3 with 6-DOF head tracking, hand tracking, and controller tracking.
You can walk around the scene and pick up, move, and drop a cube with your hands using Meta's Grab Interaction.

## How it was built
- **Meta XR Building Blocks:** Camera Rig, Controller Tracking, Hand Tracking, Grab Interaction
- **Meta Project Setup Tool** to configure Android/Quest settings
- Deployed with **Build and Run** over USB (macOS, so no Link mode)
- Video recorded with **Meta Quest Developer Hub (MQDH)**

## Problems I solved
- **Shader build error:** Meta's `Meta/Lit` shader failed to compile on Unity 6.5
  (`unrecognized identifier 'real3'` in its custom ShadowCaster pass). I embedded
  `com.meta.xr.sdk.core` into `Packages/` and removed that pass so the build succeeds.
- **Corrupted asset cache / editor freezing:** the project was in an iCloud-synced
  Desktop folder, and iCloud was syncing Unity's files during import. Moving the project
  to a non-synced folder and rebuilding the Library cache fixed it.
- **Headset still owned by the previous user:** factory reset it and paired it to my own
  developer account to enable Developer Mode.

## APK
Download `QuestHello.apk` from the [Releases](../../releases) page.

## Sources
- Meta Horizon developer docs: first Unity app tutorial and Building Blocks
  (https://developers.meta.com/horizon/develop)
- Meta Quest Developer Hub documentation
