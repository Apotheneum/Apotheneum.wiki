## Content Folders

- Ableton project folders should all be placed in `~/Apotheneum`
- Chromatik project files should all be under `~/Chromatik/Projects/Apotheneum`

## Apotheneum Launcher Plugin

The `Apotheneum Launcher` plugin must be enabled in Chromatik (program restart required). Find it in the `PLUGINS` section of the left-pane `CONTENT` tab.

<img width="190" height="110" alt="Screenshot 2025-07-21 at 3 07 51 PM" src="https://github.com/user-attachments/assets/e254b8fa-9986-4bb4-90c5-337fb6102a39" />

## Ableton Project Control Device

All Ableton sets need to include a dummy MIDI track with the show control Max 4 Live device. The device simply shows a start/stop button (these will respond to OSC messages from Vezér).

- Download [`Apotheneum Show Control.amxd`](https://github.com/Apotheneum/Apotheneum/raw/refs/heads/main/live/Apotheneum%20Show%20Control.amxd)

<img width="106" height="197" alt="Screenshot 2025-07-21 at 3 05 47 PM" src="https://github.com/user-attachments/assets/37693f5b-e74c-4f00-9a54-3d6e883156f9" />

## Download the Ableton Project Launch Script

Chromatik uses an AppleScript to force Ableton to quit without saving changes and open a new project fresh for playback. This script must live on the machine Desktop.

- Download the AppleScript [`OpenLiveProject.scpt`](https://github.com/Apotheneum/Apotheneum/raw/refs/heads/main/scripts/OpenLiveProject.scpt) from GitHub, place it on `Desktop`

## Set Privacy & Security Options

The script requires permissions in order to send keystrokes to running applications (e.g. to quit Ableton).

- Open `System Settings` and search for `Privacy`

  <img width="223" height="126" alt="Screenshot 2025-07-21 at 1 29 53 PM" src="https://github.com/user-attachments/assets/528e41f1-1ceb-4a74-85ed-8053afc56b1c" />

- On the `Privacy & Security` page, choose the `Accessibility` option

  <img width="827" height="1054" alt="Screenshot 2025-07-21 at 1 29 57 PM" src="https://github.com/user-attachments/assets/073655a5-5b2d-4dd6-b078-21e18d935d1f" />

- Add `Chromatik` to the list of applications that are allowed to control the computer

  <img width="502" height="599" alt="Screenshot 2025-07-21 at 2 46 18 PM" src="https://github.com/user-attachments/assets/d3b7b594-a605-42e1-ba27-14c6dca28a5a" />

## Launching Content from Vezér

Vezér outputs to Chromatik on port 3030 and Ableton on port 6060.

<img width="732" height="566" alt="Screenshot 2025-07-21 at 3 41 26 PM" src="https://github.com/user-attachments/assets/dc78ca6b-62b3-44fa-a499-c6e8eaca837f" />

### Opening a Chromatik Project

From Vezér, the Chromatik project can be changed by sending `/apotheneum/openProject` with a single string argument giving the path of the Chromatik `.lxp` project (do not include the `~/Chromatik/Projects/` prefix here)

<img width="560" height="132" alt="Screenshot 2025-07-21 at 3 29 04 PM" src="https://github.com/user-attachments/assets/c9dae279-4f71-4a5f-8122-069c7f4720c1" />

Note: When editing the OSC flag in Vezér, put the String argument in quotes and braces, e.g. `/apotheneum/openProject <"Apotheneum/mcslee/WaitingRoom.lxp">`

### Opening an Ableton Set

Ableton sets are similarly opened using the OSC message `/apotheneum/openLiveProject` with an argument for the Live set `.als` file.

<img width="609" height="130" alt="Screenshot 2025-07-21 at 3 00 45 PM" src="https://github.com/user-attachments/assets/bdb5a069-1776-4eea-83fc-d7daf8378a91" />

Note that this will quit Ableton and re-launch with the new set. Depending upon the complexity of the Live set, this could take 10-15 seconds or more.

To ensure a smooth transition, the `WaitingRoom` Chromatik project should be loaded first, before the Ableton set. Give the Ableton set time to completely load in the background, then load the corresponding Chromatik project and start playback a minute or two later.

<img width="988" height="569" alt="Screenshot 2025-07-21 at 3 31 21 PM" src="https://github.com/user-attachments/assets/ead87fa2-a7ba-4db4-bad6-2e84702cf504" />

### Starting + Stopping Ableton Playback

OSC messages can be sent to the Ableton show control device on port 6060 to start playback from the beginning of the file with `/start` and `/stop` to halt playback.

<img width="658" height="126" alt="Screenshot 2025-07-21 at 3 40 37 PM" src="https://github.com/user-attachments/assets/759272d0-11db-4d15-96bb-6599a9334d8b" />


