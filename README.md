<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="media/shotdraft-logo-dark.png">
    <img src="media/shotdraft-logo-light.png" alt="ShotDraft" width="440">
  </picture>
</h1>

**Draw on a scene. See the change in 3D.** Sketch a prop, direct a character and move the camera. Export the shot as a motion reference for your AI video model.

**[Download for Windows x64](https://github.com/Titorias97/ShotDraft-Beta/releases/download/v0.2.0-beta.6/ShotDraft-v0.2.0-beta.6-windows-x64.zip)** · **[Download for Linux x86_64](https://github.com/Titorias97/ShotDraft-Beta/releases/download/v0.2.0-beta.6/ShotDraft-v0.2.0-beta.6-linux-x86_64.tar.gz)** · [Install](#install) · [Release notes and checksums](https://github.com/Titorias97/ShotDraft-Beta/releases/tag/v0.2.0-beta.6)

Free beta **v0.2.0-beta.6** by SparkDesign · Runs locally in your browser · No account required

[![Sorbet Pier and High Five. Sketch a kiosk, a palm and a parasol on the pier, then draw two paths and watch Mia and Rio run in for a high five.](media/sorbet-pier.gif)](media/sorbet-pier.mp4?raw=true)

**[Watch both scenes with sound · 0:19 · MP4](media/sorbet-pier.mp4?raw=true)**

- **0:00 · Draw to Direct** — Sketch where the ice cream kiosk, palm and parasol should go. Add placement notes and preview the 3D assets from the library.
- **0:09 · Draw to Animate** — Draw a route for each runner, then set the hand contact for a high five. Watch the replay from a second angle.

**[Watch the introduction · 1:04 · MP4](media/shotdraft.mp4?raw=true)** · [Try a scene](#try-a-scene) · [Starter and Director Pro](#starter-and-director-pro) · [License](#license)

## From blockout to finished animation

[![Stormbreak side by side. Two fighters fire energy beams in the ShotDraft blockout on the left and the happyWan animation on the right.](media/stormbreak.gif)](media/stormbreak.mp4?raw=true)

**[Watch Stormbreak · 0:30 · MP4](media/stormbreak.mp4?raw=true)**

Follow the camera as the fighters trade places, then watch where the two beams meet. We staged the movement, timing and camera in ShotDraft. We gave **happyWan** the exported video and two character images to generate the final animation. Both views play at **1.5×**.

## New in beta.6

Direct a boxing exchange, stage a car chase with a tracking camera or turn a short plan into an editable sequence. Add GLB and OBJ models to a project, frame a subject in words and compare the poses before and after a change.

![A chase in the ShotDraft editor using the included Getaway scene](media/editor.png)

Open `examples/getaway.shot` from the extracted folder. Watch the cars from the kerb, then scrub to frame 66 to see the chase camera take over.

## Try a scene

Open **New / Open → Examples** and search for a scene by name. These edits work offline.

| Tool | Scene | Your first edit |
| --- | --- | --- |
| **Draw to Generate** | City Block | In **Draw to Direct**, choose **Draw to Generate**. Trace a closed outline on the ground, set its depth and preview the 3D prop. |
| **Draw to Direct** | Alley | Draw a **Set** box on a blank wall, write “Add a window” and compare the preview with the original. |
| **Draw to Animate** | Passing Cart | Select Mia’s left hand and **Grip and follow**. Draw from her wrist to the yellow handle and play the reach. |

Export **Shaded**, **Depth**, **Outline** and optional **Normal** passes with the same camera and timing. For reference clips, stills and prompt text, choose **Export video → Package for AI video**. This works in the free app. Your drawings stay out of the renders. Video export requires a separate FFmpeg installation with libx264.

![The export controls for the included Relay scene, including Normal and Package for AI video](media/export.png)

<details>
<summary>More exercises and two short films</summary>

### On the Mark

[![A drawn arrow lifts Nova’s wrist and brings the prop to eye level.](media/intro.gif)](media/intro.mp4?raw=true)

**[Watch On the Mark · 0:18 · MP4](media/intro.mp4?raw=true)**

A drawing changes an existing pose. A wall pin becomes a doorway. This custom take uses **Steady Aim** as its starting point. Try **Notes** to move a hand, or **Set pins → Place set piece here → Door frame** to add an entrance.

### Ironfall

[![The fighter braces, raises an oversized greatsword and drives it into a stone platform.](media/ironfall.gif)](media/ironfall.mp4?raw=true)

**[Watch Ironfall · 0:12 · MP4](media/ironfall.mp4?raw=true)**

Watch the fighter shift weight before the blade drops. The film uses a custom scene with sparks, color grading and sound added in post. Open `examples/greatsword.shot` from the extracted folder to compare the low guard at frame 0 with the raised guard at frame 24.

### Timing and clearance

- **First Shot.html** walks you through a [four-frame timing exercise](media/studio.gif).
- **Lift Gate** — Draw a Set arrow upward from the yellow tip. Choose **Move or resize piece → Tip over frames · pitch** and play the range.
- **Checkpoint** — At frame 51 select Rio, open **Walk terrain** and choose **Show radius only**. Drag across the image to compare the adjusted grip.

</details>

## Starter and Director Pro

The editor works on its own. If you use an AI agent that supports skills, choose the workflow you need.

**ShotDraft Starter · Included free**

Copy `skills/shotdraft-starter/` from either download into your agent’s skills folder. App updates leave separately installed skills alone. Try this prompt.

> Use `$shotdraft-starter` to make a three-second walk and show me the last frame.

**[ShotDraft Director Pro · $19 on Gumroad](https://castrohery.gumroad.com/l/ShotDraft-skill-pro)**

Every editor tool works without a skill. Director Pro adds workflows for your agent, including turning annotated frames into revisions and comparing takes across a sequence.

| Workflow | Free + Starter | Pro |
| --- | --- | --- |
| Build and revise a scene | Yes | Yes |
| Prepare reference clips and AI video packages | Included in the app | Included in the app |
| Get guidance on movement and framing | Basic | Advanced |
| Plan alternative camera angles with an agent | — | Yes |
| Check continuity across cuts with an agent | — | Yes |
| Automate side-by-side take comparisons | — | Yes |
| Generate procedural sets with an agent | — | Yes |
| Skill price | Free | $19 |

Pro helpers require Python 3.11 or newer. Video delivery also uses FFmpeg and ffprobe.

Connected AI services are optional. Review what you send to a provider. Separate charges and provider terms may apply.

## Install

Choose the package for your system and extract it to a writable folder. GitHub’s automatic source archives contain the support page and media. The application source stays private.

### Windows x64

1. Download the [ZIP](https://github.com/Titorias97/ShotDraft-Beta/releases/download/v0.2.0-beta.6/ShotDraft-v0.2.0-beta.6-windows-x64.zip) and [checksum](https://github.com/Titorias97/ShotDraft-Beta/releases/download/v0.2.0-beta.6/ShotDraft-v0.2.0-beta.6-windows-x64.zip.sha256). Compare the SHA-256 digest with the release notes.
2. Use **Extract All**. This build is unsigned. If Windows blocks it, stop and report the prompt. Keep Windows security protections enabled.
3. Double-click **Start ShotDraft.cmd**. Choose **Action** to draw your first path.

Tested on a Windows 11 x64 development machine with Edge.

### Linux x86_64

Use glibc 2.31 or newer. Download the [archive](https://github.com/Titorias97/ShotDraft-Beta/releases/download/v0.2.0-beta.6/ShotDraft-v0.2.0-beta.6-linux-x86_64.tar.gz) and [checksum](https://github.com/Titorias97/ShotDraft-Beta/releases/download/v0.2.0-beta.6/ShotDraft-v0.2.0-beta.6-linux-x86_64.tar.gz.sha256) into the same folder. Open a terminal there and run

```sh
sha256sum -c ShotDraft-v0.2.0-beta.6-linux-x86_64.tar.gz.sha256 &&
tar -xzf ShotDraft-v0.2.0-beta.6-linux-x86_64.tar.gz &&
cd ShotDraft &&
./start-shotdraft.sh examples/studio.shot
```

Run `./start-shotdraft.sh` without a file for a new project. Tested in Ubuntu 26.04 under WSL. Native desktop auto-launch is unverified. If your browser stays closed, open the local address printed in the terminal.

### Save your work

Leave the terminal open while editing. Keep projects outside the app folder. Use **Save .shot** for a single scene or **Project → Save project** for versions, references and the timeline. Check the downloaded file before choosing **Confirm saved**. If the download fails, keep the tab open and retry.

### Playback and updates

Choose **Adaptive** for everyday playback or **Cinematic** for a larger WebGPU preview, up to 1920 pixels on the long edge. The playback bar shows the renderer and resolution. CPU playback is available if the GPU is unavailable.

**Upgrading from beta.2 or earlier?** Download and extract this build once. Signed update checks and installation are on by default, including beta releases. ShotDraft checks about once daily using system curl. Choose **New / Open → Updates** to opt out or check manually. When an update is ready, save your work and reopen the same launcher. There is no forced restart. **Restore original version** disables automatic updates.

## License

SparkDesign’s free beta covers **personal and commercial projects**. You can edit the example scenes and share your edited projects and renders. SparkDesign claims no ownership of your original work.

Please direct others to the official downloads. The beta license does not permit redistributing, reselling or hosting the app as a service, publishing its source code or repackaging the unmodified example library. Director Pro is a separate purchase.

Read the full [Windows license](LICENSE.txt) or [Linux license](LICENSE-Linux.txt).

## Feedback

Search [existing issues](https://github.com/Titorias97/ShotDraft-Beta/issues) before choosing **New issue**. Include your system, ShotDraft version and steps to reproduce the problem using a built-in scene.

**Every issue is public.** Leave out editor URLs, personal paths, keys, private media, project files, AI requests, logs and account details. Do not post sensitive security reports in public issues.
