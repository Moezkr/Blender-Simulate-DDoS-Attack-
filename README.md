
<h1 align="center">Blender DDoS Attack Simulation</h1>
<p align="center">
A 3D animation made in **Blender** that explains how a **DDoS (Distributed Denial of Service) attack** takes down a data center, and how a **Cloudflare-style anti-DDoS shield** stops it.

![Blender](https://img.shields.io/badge/Blender-3D-E87D0D?logo=blender&logoColor=white) ![glTF](https://img.shields.io/badge/Models-.glb-4CAF50) ![Git LFS](https://img.shields.io/badge/Git-LFS-F05032?logo=git&logoColor=white) ![Video](https://img.shields.io/badge/Video-1080p%20%C2%B7%2024fps-FF4D5E) ![Cloudflare](https://img.shields.io/badge/Concept-Cloudflare%20Anti--DDoS-F6821F?logo=cloudflare&logoColor=white)
</p>
## Demo

<p align="center">
  <video src="https://github.com/Moezkr/Blender-Simulate-DDoS-Attack-/raw/main/DDoS_Cloudflare_720p.mp4" width="100%" controls muted playsinline>
    Your browser does not support the video tag.
  </video>
</p>


https://github.com/user-attachments/assets/2c0dff26-f5c7-4990-b871-77848fa18cec


 a botnet of gaming PCs from around the world floods a data center, the servers go red, then a golden shield dome appears and the room returns to normal.

<!-- If the player above does not load on GitHub: edit this README on github.com, drag DDoS_Cloudflare_720p.mp4 into the editor,
     and paste the https://github.com/user-attachments/... link it generates on its own line. That always gives an inline player. -->

## Architecture

<p align="center"><img src="architecture/architecture.svg" alt="DDoS attack and Cloudflare mitigation architecture (animated diagram)" width="100%"></p>

The diagram is an animated SVG (moving traffic, pulsing shield), so it plays directly on GitHub.

## What the video shows

1. **The botnet**: gaming PCs, each with a national flag, sit in a large circle around the target.
2. **The flood**: thousands of white packets stream from every PC toward the data center building.
3. **Inside the data center**: red alarm lights, smoke and overloaded server racks.
4. **"DDoS Attack"**: the title appears over the targeted building.
5. **The shield**: a golden hexagonal dome closes around the building and the packets stop at its surface.
6. **Back to normal**: the racks are calm with green status lights, and the "Cloudflare Anti-DDoS" caption appears.

## Concepts illustrated

| Idea | In the scene |
| :--- | :--- |
| **Botnet** | Many machines in different countries (flags) acting together |
| **Volumetric flood** | Swarm of packets sent at the target at the same time |
| **Service overload** | Red lights and smoke in the server room |
| **Mitigation / scrubbing** | Golden dome that absorbs and filters malicious traffic |
| **Normal operation** | Calm data center with green indicators after protection |

## Project structure

| Path | Content |
| :--- | :--- |
| `DDoS_Cloudflare_720p.mp4` | Final rendered video (1920×1080, 24 fps) |
| `architecture/` | Animated SVG diagram (`architecture.svg`) |
| `data_centre_admin_building_2.blend` | Full data center with administration building |
| `data_centre_with_racks.blend` | Data center hall with server racks |
| `data_centre_one_room.blend` | Single server room used for the interior shots |
| `*.glb` | Exported 3D models: data center, server racking system, gaming PC workspace |
| `textures/` | Rack textures and `flags/` (country flags used on the botnet PCs) |
| `.gitattributes` | Tracks `.blend` and `.glb` files with Git LFS |

## Tech stack

| Layer | Tools |
| :--- | :--- |
| 3D modeling & animation | Blender |
| Model exchange | glTF binary (`.glb`) |
| Rendering | Blender, exported as H.264 MP4 |
| Version control | Git + **Git LFS** for large 3D files |

## Getting started

```bash
# 1. Install Git LFS once (the .blend and .glb files are stored with LFS)
git lfs install

# 2. Clone the repository
git clone https://github.com/Moezkr/Blender-Simulate-DDoS-Attack-.git
cd Blender-Simulate-DDoS-Attack-
```

Then open any `.blend` file in Blender. Keep the `textures/` folder next to the `.blend` files so the flags and rack textures load correctly.

To re-render the video, open the scene, set the output to 1920×1080 at 24 fps, and choose **Render → Render Animation**.

## Notes

- This is an educational visualization. No real attack tool or network traffic is involved.
- The Cloudflare name is used only to describe the type of protection shown; this project is not affiliated with Cloudflare.
