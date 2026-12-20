# ShotDraft

**Draw on a scene. See the change in 3D.**

Sketch an arch, mark a window on a wall or draw where a hand should reach.
Preview the change, adjust the timing and export clean motion references for
AI video. ShotDraft runs locally in your browser.

**[Download for Windows x64](https://github.com/Titorias97/ShotDraft-Beta/releases/download/v0.2.0-beta.4/ShotDraft-v0.2.0-beta.4-windows-x64.zip)** · **[Download for Linux x86_64](https://github.com/Titorias97/ShotDraft-Beta/releases/download/v0.2.0-beta.4/ShotDraft-v0.2.0-beta.4-linux-x86_64.tar.gz)** · [Release notes and checksums](https://github.com/Titorias97/ShotDraft-Beta/releases/tag/v0.2.0-beta.4)

SparkDesign · Free early beta · v0.2.0-beta.4 · GPU playback with CPU fallback

## Try beta.4 in a minute

Choose **New / Open → Examples** and search for a scene by name.

| Scene | Try this |
| --- | --- |
| **Alley** | In **Draw to Direct**, draw a **Set** box on a blank wall, write “Add a window” and preview the change. |
| **City Block** | Choose **Draw to Generate** in Draw to Direct. Trace a closed outline on clear ground, set its depth and preview your 3D prop. |
| **Passing Cart** | In **Draw to Animate**, choose Mia’s left hand and **Grip and follow**. Draw from the wrist to the yellow handle and preview the reach. |
| **Lift Gate** | Draw a Set arrow from the yellow tip upward. Choose **Move or resize piece → Tip over frames · pitch** and play the range. |
| **Checkpoint** | At frame 51 select Rio, open **Walk terrain** and choose **Show radius only**. Drag across the image to compare the adjusted grip. |

These edits work offline. Export **Shaded**, **Depth** and **Outline** passes
with the same camera and timing. Drawings stay out of the renders.

### Optional agent skill

Both downloads include **ShotDraft Starter**. Copy `skills/shotdraft-starter/`
from the extracted download into your agent’s skills folder. Try asking
“Use $shotdraft-starter to make a three-second walk and show the last frame.”
The editor works without an agent. If you already installed a skill separately,
updating the app leaves that copy alone.

## On the Mark

[![A drawn arrow lifts Nova’s wrist. The prop rises to eye level while both hands stay attached.](media/intro.gif)](media/intro.mp4?raw=true)

**[Watch On the Mark · 18 seconds · MP4](media/intro.mp4?raw=true)**

Compare the original and revised pose side by side, then see a wall pin turn
into a doorway. The demo replays a drawing and a pin over a custom take based
on **Steady Aim**. The arrow adjusts an existing animation. Both edits work
offline without an AI account.

## Ironfall

[![The fighter braces, raises an oversized greatsword and drives it into the stone platform.](media/ironfall.gif)](media/ironfall.mp4?raw=true)

**[Watch Ironfall with sound · 12 seconds · MP4](media/ironfall.mp4?raw=true)**

A slow lift, a shift of weight and a fast drop sell the weight of the blade.
Watch the swing at full speed, then from a second angle. The film uses a custom scene
with sparks, color grading and sound added in post.

**Try the greatsword on Windows or Linux.** Open `examples/greatsword.shot`
from the extracted folder. Compare the low guard at frame 0 with the raised
guard at frame 24. Pause for a moment to see the sharper preview on larger
displays. The example is an editable two-second study.

## Playback and updates

Choose **Adaptive** for everyday playback or **Cinematic** for a larger
WebGPU preview, up to 1920 pixels on the long edge. The playback bar shows
the renderer and size in use. If GPU playback is unavailable, you can still
work on the CPU.

**Upgrading from beta.2 or earlier?** Download and extract this build once.
Automatic signed update checks and installation are enabled by default, including
betas. Checks use system curl about once daily. Choose **New / Open → Updates**
to opt out or check manually. Keep the app in a writable folder. There is no
forced restart. Save your work and reopen the same launcher when an update is
ready. Restore original version disables automatic updates. ShotDraft warms its
renderer during startup. Performance varies by scene and hardware.

## Try it yourself

| What you want to change | What to do |
| --- | --- |
| Where the hand goes | In **Notes**, select the right hand and draw from the wrist. Add the note and preview the gesture beside the original. |
| When the hand arrives | Open **First Shot.html** for the [four-frame timing exercise](media/studio.gif). |
| Where the entrance goes | In **Set pins**, click an empty wall and add a pin. Choose **Place set piece here** and **Door frame**, then preview the placement. |

## Install

Download the package for your system. The automatic GitHub source archives
contain this feedback page and its media. The application source stays private.

### Windows x64

1. Download the [ZIP](https://github.com/Titorias97/ShotDraft-Beta/releases/download/v0.2.0-beta.4/ShotDraft-v0.2.0-beta.4-windows-x64.zip) and [checksum](https://github.com/Titorias97/ShotDraft-Beta/releases/download/v0.2.0-beta.4/ShotDraft-v0.2.0-beta.4-windows-x64.zip.sha256). Check the SHA-256 digest against the release notes.
2. Use **Extract All**. This build is unsigned. If Windows blocks it, stop and report the prompt. Keep Windows security protections enabled.
3. Double-click **Start ShotDraft.cmd**. Choose **Action** to draw your first path.

Tested on a Windows 11 x64 development machine with Edge.

### Linux x86_64

Use glibc 2.31 or newer. Download the [archive](https://github.com/Titorias97/ShotDraft-Beta/releases/download/v0.2.0-beta.4/ShotDraft-v0.2.0-beta.4-linux-x86_64.tar.gz) and [checksum](https://github.com/Titorias97/ShotDraft-Beta/releases/download/v0.2.0-beta.4/ShotDraft-v0.2.0-beta.4-linux-x86_64.tar.gz.sha256) into the same folder. Open a terminal there and run

```sh
sha256sum -c ShotDraft-v0.2.0-beta.4-linux-x86_64.tar.gz.sha256 &&
tar -xzf ShotDraft-v0.2.0-beta.4-linux-x86_64.tar.gz &&
cd ShotDraft &&
./start-shotdraft.sh examples/studio.shot
```

Run `./start-shotdraft.sh` without a file for a new project. Tested in Ubuntu
26.04 under WSL. Native desktop auto-launch is unverified. If your browser
stays closed, open the local address printed in the terminal.

### Keep your work

Leave the terminal open while editing. Use **Save .shot** for a single scene
or **Project → Save project** for versions, references and the timeline.
Check the downloaded file before choosing **Confirm saved**. If the download
fails, keep the tab open and retry.

## What’s included

- Edit and preview scenes offline without an account. Open **First Shot.html** for a guided exercise.
- Export stills locally. Video export requires a separate FFmpeg installation with libx264.
- Review AI requests offline. Connected AI is optional and a provider may charge for each request.

The core app is free. All beta features are free for personal and commercial
projects under the [Windows license](LICENSE.txt) or [Linux license](LICENSE-Linux.txt).
SparkDesign may offer optional premium features in future releases.

## Feedback

Search [existing issues](https://github.com/Titorias97/ShotDraft-Beta/issues)
before choosing **New issue**. Include your system, the version and steps
using a built-in scene.

**Every issue is public.** Leave out editor URLs, personal paths, keys, private
media, project files, AI requests, logs and account details. Do not post
sensitive security reports in public issues.
