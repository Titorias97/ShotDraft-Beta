<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="media/shotdraft-logo-dark.png">
    <img src="media/shotdraft-logo-light.png" alt="ShotDraft" width="440">
  </picture>
</h1>

**Direct the movement before you generate the video.** Block a scene in 3D, play it from the camera you want and export a visual reference for your AI video model. Change the timing or try a new angle without starting over.

**[Download for Windows x64](https://github.com/Titorias97/ShotDraft-Beta/releases/download/v0.2.0-beta.8/ShotDraft-v0.2.0-beta.8-windows-x64.zip)** · **[Download for Linux x86_64](https://github.com/Titorias97/ShotDraft-Beta/releases/download/v0.2.0-beta.8/ShotDraft-v0.2.0-beta.8-linux-x86_64.tar.gz)** · [Install](#install) · [Release notes and checksums](https://github.com/Titorias97/ShotDraft-Beta/releases/tag/v0.2.0-beta.8)

Free beta **v0.2.0-beta.8** by SparkDesign · Runs locally in your browser · No account required

<p align="center">
  <a href="https://www.youtube.com/watch?v=w6LxuytKZJc">
    <img src="https://i.ytimg.com/vi/w6LxuytKZJc/maxresdefault.jpg" width="480" alt="Stop Explaining, Start Drawing — ShotDraft launch trailer"><br>
    <strong>Watch the launch trailer on YouTube</strong>
  </a>
</p>

<p align="center">
  <a href="media/kart-race.mp4?raw=true"><img src="media/kart-race.gif" width="100%" alt="Kart race from the starting grid to the jump. ShotDraft blockout on the left, finished animation on the right."></a>
</p>

**[Watch the full kart race · 3:03 · 1080p MP4 with sound · 81 MB](media/kart-race.mp4?raw=true)**

Watch the pack leave the grid. The ShotDraft blockout on the left sets the timing and camera. The finished animation on the right was made separately.

[New in beta.8](#new-in-beta8) · [First shot](#your-first-shot) · [Watch the demos](#demo-gallery) · [Director Pro](#starter-and-director-pro) · [Changelog](CHANGELOG.md) · [Roadmap](ROADMAP.md) · [Feedback](#feedback)

## Direct a scene from start to finish

- **Action.** Draw a route, stage a boxing exchange or match a hand to a mark on a specific frame. Replay the approach, contact and recovery.
- **Camera.** Follow a car through a bend, then cut to the driver. Change the framing while the action stays in place.
- **Your own set.** Bring GLB or OBJ models into a project, sketch a prop or mark a frame for an agent to revise. The camera, movement and notes stay editable.
- **A whole sequence.** Start with a short text plan, watch the rough cut and open individual shots to refine them. Keep the editable files for the next revision.
- **Clean references.** Export synchronized motion, depth and outline clips, plus stills and prompt text. Review locally before sharing anything with a video service.

## New in beta.8

Draw on the paused shot, then use the sketch to arrange the set and pose the cast.

- **Draw a walk or a camera move.** Trace a route in the picture and compare the same frame before applying it. Redraw a marked section, place a step on an exact frame or send the camera out and back.
- **Sketch over a frame.** In **Draw to Direct**, use pens, ovals, a partial eraser and colors picked from the shot. Move or resize a sketch without redrawing it. Drawings stay out of exported clips.
- **Arrange with your sketch as a guide.** Open **World Builder** and drag people and props into place under the drawing.
- **Pose a mannequin by hand.** Choose **Pose** and pull a hand, foot, elbow, knee, head or the hips. The ankles stay planted when you lower the hips.
- **Try an experimental reach.** **Reach** adds a lean, **Step** adds one step and a return, and **Follow** leads a walk by the hand. All three start off. **Step** and **Follow** do not avoid obstacles. Check the feet and the path at normal speed.
- **Play Draft more steadily on the CPU.** **Adaptive** lowers the preview size during playback when needed. Pausing restores the full still.

Keep an untouched copy of projects from beta.7. Older builds can reject custom pen sizes and elbow poses saved in beta.8. See the [changelog](CHANGELOG.md).

## More ways to direct

Try **New / Open → Empty stage** and choose **Blocking**. Add a person, scrub forward and click the destination on the map. Play the move, then choose **Camera → Follow** to see it from a moving camera.

| If you want to… | Try this |
| --- | --- |
| Leave the performance to the video model | Use a colored marker for a runner and keep the lead in full detail. Drag their paths, move the camera and retime the crossing. |
| Make a hit change the next move | Draw a volley, link a running dodge or a shield, then time the reply from recovery. Rehearse the exchange before applying it. |
| Stage an aerial fight | Chain strikes, follow the pursuit and knock a flyer through a breakable obstacle. Check the landing from the shot camera. |
| Bring a simple creature to life | Shape a wing, select its partner in the shot and preview a mirrored flap. Alternate legs or move a pair together. |
| Direct a quieter scene | Seat two people at a table, time a gesture and pass a prop between them. Check who holds it before and after the handoff. |

## See the timing of a counterpunch

> “Can we see the uppercut miss and the counter land?”

[![Last Round. Teal blocks a body shot. Gold slips the uppercut and counters.](media/last-round.gif)](media/last-round.mp4?raw=true)

**[Watch Last Round at 24 fps](media/last-round.mp4?raw=true)** · The wide shot shows the footwork. The cut brings us close enough to see daylight between the glove and the chin.

This take uses the **Brace** drill from the free beta with a custom rooftop ring, gloves and two camera angles. Change the framing in ShotDraft and replay the same exchange without moving either fighter.

## Your first shot

[Install ShotDraft](#install) and start it. This exercise works offline.

1. **Open the practice shot.** In the start window, stay on **Templates** and choose **Draw a walk**. From the editor, choose **New / Open** first.
2. **Draw the route.** Drag from Mira’s feet to the gold mark, bending the line on the way, then release. The three-second walk loops.
3. **Compare and keep it.** Pause at the turn and choose **Show original** to see the same frame before your change. Choose **Apply path** to keep the walk or **Discard** to leave the shot alone. One **Undo** restores the previous route.
4. **Save a copy.** Choose **Save .shot** and pick a place outside the app folder.

**Next, sketch and pose.** Pause and choose **Draw to Direct**. Draw where Mira should stand, then choose **World Builder**. Drag her into place, which shifts her whole walk. Choose **Pose** and pull a hand. A single pose key holds across the shot. **Apply & return** keeps the change. Review your drawing against the updated shot before you draw again.

### Try a different camera angle

Use the original **Brace** drill.

1. **Open the drill.** After extracting the app, drag `docs/brace.shot` onto **Start ShotDraft.cmd** on Windows. On Linux, run `./start-shotdraft.sh docs/brace.shot` from the app folder. Leave the terminal open.
2. **Loop the exchange.** Go to frame **8** and click **In**, then go to **91** and click **Out**. Enable **Loop** and play. Watch the block at frame **42**, the slip at **63** and the counter at **78**.
3. **Reframe the miss.** Pause at **63**. Under **Camera → Frame a subject**, choose **rune**, **Medium** and **Left side**, then click **Frame**. Replay the loop and watch the gap between the fist and the face. Use **Undo** to compare, or **Save .shot** to keep a copy outside the app folder.

**Draw an effect.** Open Skyfall and choose **Draw to Direct → Effect → Beam**. Draw from the lantern to the glider. Preview the change, then apply it. [Watch the edit · 10 s](media/drawing.mp4?raw=true) · [Export a reference clip](#from-a-scene-to-an-ai-video-package)

[Watch the introduction · 1:04](media/shotdraft.mp4?raw=true) · [Install and troubleshoot](#install)

## Demo gallery

Choose a preview to open a short, silent MP4. All seven demos use scenes included in the free beta. Open the named file in the extracted folder to try it yourself.

| [![Teal boxer jabbing into a raised guard](media/boxing-preview.jpg)](media/boxing.mp4?raw=true) | [![Camera close to the exchange between two actors](media/camera-preview.jpg)](media/camera.mp4?raw=true) |
| --- | --- |
| **[Boxing · 4 s](media/boxing.mp4?raw=true)** — Watch the jab, slip and counter in `docs/rhythm.shot`. | **[Camera direction · 5 s](media/camera.mp4?raw=true)** — Follow the push-in and reverse angle in `examples/exchange-cinema.shot`. |
| [![Camera following two cars into a bend](media/vehicles-preview.jpg)](media/vehicles.mp4?raw=true) | [![Runners crossing between two spectator sections](media/crowds-preview.jpg)](media/crowds.mp4?raw=true) |
| **[Vehicle chase · 4 s](media/vehicles.mp4?raw=true)** — See the camera pick up the cars in `examples/getaway.shot`. | **[Crowds · 4 s](media/crowds.mp4?raw=true)** — Track the gold runners between spectators in `docs/crowd-parade.shot`. |
| [![Arrow drawn between the lantern and glider in Skyfall](media/drawing-preview.jpg)](media/drawing.mp4?raw=true) | [![Ferry draft with a driver and passenger](media/film-preview.jpg)](media/film.mp4?raw=true) |
| **[Draw to Direct · 10 s](media/drawing.mp4?raw=true)** — Draw and preview a beam in `examples/skyfall.shot`. | **[Film drafting · 8 s](media/film.mp4?raw=true)** — Read three lines of `examples/ferry.plan`, then watch excerpts from shots 25–27. |

### From a scene to an AI video package

[![Relay in Shaded, Depth, Ink and Normal at the same instant](media/export-preview.jpg)](media/export.mp4?raw=true)

**[Watch the four passes · 4 s](media/export.mp4?raw=true)** — Follow the yellow marker in `examples/relay.shot`. Each view shares the same camera and timing.

Choose **Export video → Package for AI video** for reference clips, stills and prompt text. This is free. Video export needs FFmpeg with libx264. Review the files before sending them to any service.

<details>
<summary>Open the editor and export screenshots</summary>

![Getaway in the ShotDraft editor](media/editor.png)

Scrub to frame 66 in Getaway to see the chase camera take over.

![Relay export controls with Normal and Package for AI video](media/export.png)

</details>

<details>
<summary>Try more scenes and drawing exercises</summary>

[![Sorbet Pier and High Five. Sketch a kiosk, a palm and a parasol on the pier, then draw two paths and watch Mia and Rio run in for a high five.](media/sorbet-pier.gif)](media/sorbet-pier.mp4?raw=true)

**[Watch both scenes with sound · 0:19 · MP4](media/sorbet-pier.mp4?raw=true)**

- **0:00 · Draw to Direct** — Sketch where the ice cream kiosk, palm and parasol should go. Add placement notes and preview the 3D assets from the library.
- **0:09 · Draw to Animate** — Draw a route for each runner, then set the hand contact for a high five. Watch the replay from a second angle.

Open **New / Open → Examples** and search for a scene by name. These edits work offline.

| Tool | Scene | Your first edit |
| --- | --- | --- |
| **Draw to Generate** | City Block | In **Draw to Direct**, choose **Draw to Generate**. Trace a closed outline on the ground, set its depth and preview the 3D prop. |
| **Draw to Direct** | Alley | Draw a **Set** box on a blank wall, write “Add a window” and compare the preview with the original. |
| **Draw to Animate** | Passing Cart | Select Mia’s left hand and **Grip and follow**. Draw from her wrist to the yellow handle and play the reach. |

### On the Mark

[![A drawn arrow lifts Nova’s wrist and brings the prop to eye level.](media/intro.gif)](media/intro.mp4?raw=true)

**[Watch On the Mark · 0:18 · MP4](media/intro.mp4?raw=true)**

A drawing changes an existing pose. A wall pin becomes a doorway. This custom take uses **Steady Aim** as its starting point. Try **Notes** to move a hand, or **Set pins → Place set piece here → Door frame** to add an entrance.

### Ironfall

[![The fighter braces, raises an oversized greatsword and drives it into a stone platform.](media/ironfall.gif)](media/ironfall.mp4?raw=true)

**[Watch Ironfall · 0:12 · MP4](media/ironfall.mp4?raw=true)**

Watch the fighter shift weight before the blade drops. The film uses a custom scene with sparks, color grading and sound added in post. Open `examples/greatsword.shot` from the extracted folder to compare the low guard at frame 0 with the raised guard at frame 24.

### Timing and clearance

- **First Shot.html** walks you through a four-frame timing exercise.
- **Lift Gate** — Draw a Set arrow upward from the yellow tip. Choose **Move or resize piece → Tip over frames · pitch** and play the range.
- **Checkpoint** — At frame 51 select Rio, open **Walk terrain** and choose **Show radius only**. Drag across the image to compare the adjusted grip.

</details>

## Starter and Director Pro

The editor works on its own. If you use an AI agent that supports skills, choose the workflow you need.

**ShotDraft Starter · Included free**

Copy `skills/shotdraft-starter/` from either download into your agent’s skills folder. App updates leave separately installed skills alone. Try this prompt.

> Use `$shotdraft-starter` to make a three-second walk and show me the last frame.

**[ShotDraft Director Pro · $19 on Gumroad](https://castrohery.gumroad.com/l/ShotDraft-skill-pro)**

[![Four camera takes of the same handoff at frame 30](media/director-pro-preview.jpg)](media/director-pro.mp4?raw=true)

**[Watch Director Pro · 12 s](media/director-pro.mp4?raw=true)** — Compare four Last Token takes at frames 24 and 30. Watch the departing fingers in B and D. Inspect both cuts in Trio, then see the selected take with matching Shaded, Depth, Outline and Normal passes.

Every editor tool and the AI video export are free in the beta. The difference is how much work the skill guides your agent through.

| Task | Free app + Starter | Director Pro |
| --- | --- | --- |
| Block one action | Make an editable shot and check a preview | Start from the same shot and compare alternative takes |
| Revise a drawing | Place a prop or adjust a path from a note | Reconcile linked marks, timing and protected ranges |
| Review movement and camera | Inspect a key frame and adjust framing | Compare synchronized angles and inspect contact and release |
| Work across cuts | Use the app’s sequence tools | Check continuity and source frames on both sides of each cut |
| Build sets | Draw and place scenery in the editor | Generate reusable geometry from a procedural recipe |
| Deliver references | Export clips, stills and prompt text in the app | Prepare prompts by beat and verify media timing and file hashes |
| Skill price | Free | $19 |

Pro helpers require Python 3.11 or newer. Video delivery also uses FFmpeg and ffprobe.

Connected AI services are optional. Review what you send to a provider. Separate charges and provider terms may apply.

## Install

Choose the package for your system and extract it to a writable folder. GitHub’s automatic source archives contain the support page and media. The application source stays private.

### Windows x64

1. Download the [ZIP](https://github.com/Titorias97/ShotDraft-Beta/releases/download/v0.2.0-beta.8/ShotDraft-v0.2.0-beta.8-windows-x64.zip) and [checksum](https://github.com/Titorias97/ShotDraft-Beta/releases/download/v0.2.0-beta.8/ShotDraft-v0.2.0-beta.8-windows-x64.zip.sha256). Compare the SHA-256 digest with the release notes.
2. Use **Extract All**. The Windows executable has no publisher certificate. If Windows blocks it, stop and report the prompt. Keep Windows security protections enabled.
3. Double-click **Start ShotDraft.cmd**. Then follow [Your first shot](#your-first-shot).

Tested on a Windows 11 x64 development machine with Edge.

### Linux x86_64

Run `ldd --version` first. The Linux build requires glibc 2.43 or newer. Download the [archive](https://github.com/Titorias97/ShotDraft-Beta/releases/download/v0.2.0-beta.8/ShotDraft-v0.2.0-beta.8-linux-x86_64.tar.gz) and [checksum](https://github.com/Titorias97/ShotDraft-Beta/releases/download/v0.2.0-beta.8/ShotDraft-v0.2.0-beta.8-linux-x86_64.tar.gz.sha256) into the same folder. Open a terminal there and run

```sh
sha256sum -c ShotDraft-v0.2.0-beta.8-linux-x86_64.tar.gz.sha256 &&
tar -xzf ShotDraft-v0.2.0-beta.8-linux-x86_64.tar.gz &&
cd ShotDraft &&
./start-shotdraft.sh
```

Then follow [Your first shot](#your-first-shot). To open a scene directly, add its name, as in `./start-shotdraft.sh docs/brace.shot`. Tested in Ubuntu 26.04 under WSL. Native desktop auto-launch is unverified.

### If the editor does not open

Keep the launcher terminal open. Paste its local address into your browser on the same computer. Keep that address private. If video export is unavailable, you can still edit and save without FFmpeg.

### Save your work

Leave the terminal open while editing. Keep projects outside the app folder. Use **Save .shot** for a single scene or **Project → Save project** for versions, references and the timeline. Check the downloaded file before choosing **Confirm saved**. If the download fails, keep the tab open and retry.

### Playback and updates

Choose **Adaptive** for everyday playback or **Cinematic** for a larger WebGPU preview, up to 1920 pixels on the long edge. The playback bar shows the renderer and resolution. CPU playback is available if the GPU is unavailable.

**Upgrading from beta.2 or earlier?** Download and extract this build once.

Automatic updates are on by default, including beta releases. ShotDraft verifies the signature before it activates an update. ShotDraft checks about once daily using system curl. Choose **New / Open → Updates** to opt out or check manually. When an update is ready, save your work and reopen the same launcher. There is no forced restart. **Restore original version** disables automatic updates.

## License

SparkDesign’s free beta covers **personal and commercial projects**. You can edit the example scenes and share your edited projects and renders. SparkDesign claims no ownership of your original work.

Please direct others to the official downloads. The beta license does not permit redistributing, reselling or hosting the app as a service, publishing its source code or repackaging the unmodified example library. Director Pro is a separate purchase.

Read the full [Windows license](LICENSE.txt) or [Linux license](LICENSE-Linux.txt).

## Feedback

Search [existing issues](https://github.com/Titorias97/ShotDraft-Beta/issues) before choosing **New issue**. Include your system, ShotDraft version and steps to reproduce the problem using a built-in scene.

**Every issue is public.** Leave out editor URLs, personal paths, keys, private media, project files, AI requests, logs and account details. Do not post sensitive security reports in public issues.
