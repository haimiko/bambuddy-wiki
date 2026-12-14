---
title: Camera Recordings
description: Record a printer's camera on the server, as full video or as a timelapse
---

# Camera Recordings

Record a printer's camera from the camera window, either as the full live video or as a timelapse with your own frame interval. The recording runs on the Bambuddy server, so it keeps going after you close the browser, and the results are kept on the **Recordings** page.

This is separate from the printer's own timelapse and from the [layer-based timelapse](camera.md#layer-based-timelapse) of external cameras: those are made per print and attached to the print's archive, while a recording starts and stops when you say so, works with every camera, and is not tied to a print.

---

## :material-record-rec: Starting a Recording

Open the printer's camera ([Opening the Camera](camera.md#opening-the-camera)). Both view modes have two buttons next to the view controls; the embedded viewer shows them as icons only.

| Button | What it records |
|--------|-----------------|
| :material-record-circle: **Record** | The live stream as it is, in real time. Started while the printer is printing, it stops and saves when that print finishes, fails or is cancelled; otherwise it runs until you stop it |
| :material-timer-outline: **Timelapse** | One frame every few seconds or every few frames, played back fast. Opens the timelapse settings first |

While a recording runs, its button turns into a red **Stop** button with the time recorded so far (and the frame count for a timelapse). **Stop** finishes the file and saves it. A printer can run one video and one timelapse at the same time, but not two of the same kind.

![Camera window with a timelapse running: the red dot and the timelapse button with its frame count](../assets/images/recordings/camera-window-recording.png)

!!! tip "You can close the window"
    The recording does not depend on the camera window or the browser. Close the tab, shut the laptop, or open the camera on another device: the buttons there show the running recording and can stop it.

!!! note "One camera connection"
    A recording is one more viewer of the printer's shared camera connection, like a second browser window. Recording while you watch does not open a second stream to the printer, and stopping the camera window does not stop the recording. Opening the camera this way also switches on the [chamber light for the camera](camera.md#chamber-light-for-the-camera) where that is set up, as watching does.

---

## :material-timer-cog: Timelapse Settings { #timelapse-settings }

**Timelapse** opens a small panel:

| Setting | Description |
|---------|-------------|
| **Every N seconds** / **Every N frames** | How frames are picked. By time: one frame every 0.5 to 3600 seconds. By frames: keep one frame out of every 1 to 10,000 the camera sends; the panel shows how many seconds that is at the camera's current frame rate |
| **Playback speed** | Frames per second of the finished video, 1 to 60 |
| **Stop automatically when the print finishes** | Ends and saves the timelapse when the print on that printer finishes, fails or is cancelled. Ticked for you when the printer is printing |

Below the settings the panel shows how much faster than real time the result plays, and how long the video would be for a 1, 3 and 8 hour print. **Recommended defaults** puts the settings back to the defaults; your last settings are remembered in the browser.

### Choosing an Interval

The default is **one frame every 10 seconds, played at 30 fps**: 300 times real time, so an hour of printing becomes 12 seconds of video and a 3 hour print 36 seconds. That keeps long prints watchable and short ones still long enough to see.

| Print length | Interval | At 30 fps |
|--------------|----------|-----------|
| Under 1 hour | 2 to 5 s | 24 s to 1 min per hour |
| 1 to 6 hours | 10 s (default) | 12 s per hour |
| Overnight, 8 hours and more | 20 to 30 s | 4 to 6 s per hour |

Choose **by time** for a steady pace whatever the camera does. **By frames** follows the camera's own rate, which can change (a built-in camera on the chamber-image models sends far fewer frames than an RTSP camera), so the same setting gives a different pace on different printers.

!!! note "Not layer by layer"
    Frames are taken by the clock, so the print head is wherever it happens to be. For one frame per layer with an external camera, use the [layer-based timelapse](camera.md#layer-based-timelapse).

!!! note "Stopping at print end"
    The timelapse stops only after it has seen the printer printing. Started on an idle printer with the box ticked, it waits for a print to start and stops when that print ends, so you can start it a moment before you start the print.

---

## :material-filmstrip-box-multiple: Recordings Page

**Recordings** in the sidebar lists everything recorded, newest first.

![Recordings page with a timelapse in progress](../assets/images/recordings/recordings-page.png)

- **Recording now** at the top lists the recordings in progress with their printer, kind, settings and time so far, and a **Stop** button for each. A warning sign means the camera is not sending frames at the moment; the recording waits and carries on when it comes back.
- Below that, each saved recording is a card with its thumbnail, printer, kind, date, length, size and, for a timelapse, its settings and the print it recorded.
- Filter by printer and by kind (**Live video** or **Timelapse**). The header shows the space recordings use and the free space on Bambuddy's data volume.

Each card can:

| Action | Description |
|--------|-------------|
| :material-play: **Play** | Plays the video in the browser, at the speed chosen in the player (see below) |
| :material-download: **Download** | Saves the MP4, named after the recording's title (or the print's or printer's name), its kind and start time |
| :material-pencil: **Rename** | Gives the recording a title of your own; empty goes back to the name of the print it recorded, or of the printer |
| :material-delete: **Delete** | Deletes the video, its thumbnail and its details. A recording has to be stopped first |

### Playback Speed

The player's :material-speedometer: speed menu plays a recording faster than it was recorded, and remembers your choice for the next one:

- **1× to 16×**: the browser plays the video faster.
- **Skip frames, 32× to 256×**: the player jumps ahead while the video plays and shows only the frames it lands on. At 256× an hour of video takes about 14 seconds.

Recordings keep a keyframe every second, so the jumps stay quick. Recordings made before this change have keyframes further apart and skip more coarsely.

### Status

| Status | Meaning |
|--------|---------|
| **Recording** | Still running |
| **Finalizing** | Stopped; the file is being finished |
| **Completed** | Saved |
| **Interrupted** | Bambuddy stopped or restarted during the recording. The video up to that point is saved |
| **Failed** | Nothing could be saved, for example because the camera never sent a frame. The card says why |

---

## :material-cog: How It Works

- **Format:** MP4 with H.264 video, playable in every browser and video player. The thumbnail is taken one second into a video, and from the last frame of a timelapse, which shows the finished print. Recordings are encoded with ffmpeg, which the Docker image includes; a native install needs [ffmpeg installed](camera.md#installing-ffmpeg).
- **Frame rate:** a live video plays in real time at the stream's frame rate: 30 fps for the built-in RTSP cameras, 5 fps for the models whose built-in camera sends still images, and up to 15 fps for external cameras. When the camera sends fewer frames than that for a moment, the last frame is repeated, so a slow or stalling camera does not make the video run fast.
- **Camera drop-outs:** when the camera stops sending, the recording reconnects on its own, waiting 2 seconds at first and up to a minute between tries. The video continues where it left off.
- **Restarts:** a recording running when Bambuddy stops is saved as **Interrupted** at the next start, and a new recording with the same settings starts in its place, so a timelapse across an update loses only the minutes of the restart.
- **Deleted printer:** deleting a printer stops its recordings and saves what they recorded; the recordings stay on the Recordings page.
- **Rotation:** the printer's camera rotation setting is applied to the video.

### Storage

Files are kept in `recordings/` under Bambuddy's data folder (`DATA_DIR`, or the install folder when it is not set), so they survive container updates like the rest of the data. Each recording has an `.mp4`, a `.jpg` thumbnail and a `.json` file with its details. While recording, the video is written to a `.part.mp4` file, which becomes the `.mp4` when it is finished.

!!! warning "Watch the disk space"
    A live video of a 30 fps camera takes about 0.5 to 1.5 GB an hour, depending on the camera and how much moves. A timelapse at the default settings takes a few MB an hour. Recordings are never deleted automatically: delete what you don't need from the Recordings page.

---

## :material-shield-account: Permissions

Recording needs **View Camera** (`camera:view`) to start, stop, list, play, download, rename and delete recordings, and the user's [printer access](authentication.md#printer-access) applies: a recording of a printer they can't use is not listed for them.

**View Camera During Own Prints** (`camera:view_own`) does not cover recordings. A recording outlasts the print it was started during and can show other users' prints, so it needs the full camera permission.

The video and thumbnail load with a [media token](../reference/api.md#media-token) like other images and videos in the app. See [Camera Recordings in the API reference](../reference/api.md#camera-recordings) for the endpoints.
