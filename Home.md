# Welcome to the MetaDyn SDK Wiki

The **MetaDyn SDK (`com.metadyn.sdk`)** is the official Unity 6 package for building open, self-hostable, multiplayer 3D web spaces with zero platform lock-in. Author in Unity 6, deploy to standard desktop and mobile browsers via WebGL2 (with progressive WebXR), and host on your own infrastructure.

**Latest Release:** [`v1.5.0`](https://github.com/MetaDyn/MetaDynSDK/releases/latest) · **Platform:** [metadyn.xyz](https://metadyn.xyz) · **Dashboard:** [dashboard.metadyn.xyz](https://dashboard.metadyn.xyz) · **Contact:** info@metadyn.xyz

---

## Quick Navigation

| Resource | Purpose |
| :--- | :--- |
| **[Getting Started](Getting-Started)** | Unity 6 setup, UPM installation, and first WebGL deployment |
| **[Package Architecture & Samples](Package-Architecture)** | `Runtime/`, `Editor/`, and importable `Samples~/` overview |
| **[Package Architecture & Samples](Package-Architecture)** | `Runtime/`, `Editor/`, and importable `Samples~/` overview |
| **[SDK Components](SDK Components)** | Currently available SDK Components |
| **[Multiplayer & Audio](Multiplayer-and-Audio)** | UGS Multiplayer Sessions, NGO Distributed Authority, and WebRTC spatial voice |
| **[Avatars & Persistent Media](Avatars-and-Media)** | Runtime GLB avatars and Persistent Picture Frames (`MetaDynEmptyFrame`) |
| **[Hosting & Deployment](Hosting-and-Deployment)** | BYO hosting with Netlify PAT, private cloud (VPC), or on-prem Nginx |
| **[Project Board (Kanban)](https://github.com/MetaDyn/MetaDynSDK/projects)** | Active sprint status, roadmap items, and release milestones |
| **[Issue Tracker](https://github.com/MetaDyn/MetaDynSDK/issues)** | Bug reports, feature requests, and known issues |
| **[Releases & Changelog](https://github.com/MetaDyn/MetaDynSDK/releases)** | Versioned UPM tags and release notes |

---

## Supported Baseline (`v1.5.0`)

| Requirement | Verified Version / Target |
| :--- | :--- |
| **Unity Engine** | Unity 6 (`6000.0.67f1`) |
| **Render Pipeline** | Universal Render Pipeline (URP `17.0.4`) |
| **Primary Target** | WebGL2 (Desktop & Mobile browsers; progressive WebXR) |
| **Core UPM Dependencies** | Netcode for GameObjects `2.7.0`, Multiplayer Services `2.3.0`, Authentication `3.7.0`, Vivox `16.10.0`, glTFast `6.14.1` |

---

## Installing via Unity Package Manager (UPM)

1. Open your Unity 6 project and go to **Window → Package Manager**.
2. Click **`+` → Add package from git URL...**
3. Enter the tagged release URL (recommended for production stability):

    https://github.com/MetaDyn/MetaDynSDK.git#v1.5.0

4. If using **Persistent Picture Frames** in WebGL, open the **Samples** tab on the MetaDyn SDK package and import **`PictureFrameWebGL`** so the browser image-picker bridge is included in your build.

---

## Core Capabilities

* **Multiplayer (UGS Distributed Authority):** Built on Unity Gaming Services Multiplayer Sessions and Netcode for GameObjects (NGO) Distributed Authority over Relay WSS—eliminating legacy host-migration stalls when participants join or leave.
* **Browser-First Voice & Chat:** Peer-to-peer WebRTC spatial voice (HRTF) and Distributed Authority text chat for WebGL, alongside native Vivox support.
* **Runtime Avatars:** Registry-backed avatar spawning plus runtime GLB avatar loading and restoration.
* **Persistent Picture Frames:** Drop-in `MetaDynEmptyFrame` component supporting authenticated in-world image upload, replacement, multi-client sync, and cross-session persistence.
* **Creator Interaction & Validation:** Ready-to-use interactive components, branded Inspectors, and built-in SDK preflight validation.
* **Self-Custody Hosting:** Deploy static Unity WebGL builds directly to your own Netlify account (BYO PAT), private cloud VPC, or on-premises Nginx server.

---

## Reporting Bugs & Tracking Work

We manage SDK development publicly through GitHub **Issues** and **Projects**:

* **Found a bug?** [Open a Bug Report](https://github.com/MetaDyn/MetaDynSDK/issues/new) and include:
  * MetaDyn SDK version (e.g., `v1.5.0`) and Unity version (e.g., `6000.0.67f1`)
  * Target platform & browser/OS (e.g., WebGL2 on Chrome / macOS)
  * Console logs (filter by `[MetaDyn UGS]`, `[UGS DA]`, `[MetaDyn VOICE]`, or browser console errors)
  * Minimal steps to reproduce
* **Requesting a feature or integration?** [Open a Feature Request](https://github.com/MetaDyn/MetaDynSDK/issues/new) describing your use case and target deployment environment.
* **Track progress:** View live sprint status and upcoming patch releases (`v1.5.1`, `v1.6.0`) on the [MetaDyn SDK Project Board](https://github.com/MetaDyn/MetaDynSDK/projects).

---

## Licensing & Support

* **License:** The MetaDyn SDK is governed by the terms in [`LICENSE.md`](https://github.com/MetaDyn/MetaDynSDK/blob/main/LICENSE.md).
* **Self-Serve & Organization Tiers:** Manage your spaces and account at [dashboard.metadyn.xyz](https://dashboard.metadyn.xyz).
* **Enterprise Launchpad & Pilots:** For custom WebGL optimization, private VPC/on-prem deployment, or security architecture reviews, contact **info@metadyn.xyz**.