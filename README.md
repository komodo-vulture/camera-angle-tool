# Camera Angle Tool

[한국어](README.ko.md)

A browser tool for planning camera angles and camera moves for AI video. Block a scene with simple 3D stand-ins, choose a lens, set a move, and get the angle as an image, start / end frames, a short reference clip, and prompt text.

![Demo: a jib crane move](assets/demo.gif)

No install, no build, no account. It is one HTML file that runs in the browser on a phone or a computer.

## What it does

| | |
|---|---|
| **Scene** | Several subjects (mannequins or your own `.glb` / `.obj` models), a top-down layout map, and angle presets such as low angle, bird's-eye and Dutch |
| **Camera** | Lenses 14–200mm, sensor sizes, fisheye (full or circular), anamorphic 2× and 1.33×, depth of field with focus on a subject |
| **Moves** | Pan, tilt, dolly, truck, boom, pedestal, zoom, orbit, jib, dolly zoom, rack focus, roll, handheld. Stack them or use ready-made sets |
| **Custom moves** | Place keyframes, or record a live take by moving the camera by hand |
| **Speed** | Length, playback speed, and a speed curve you draw to go fast, then slow |
| **Light** | Direction, height, intensity, colour temperature, and presets such as Rembrandt, rim light and low-key |
| **Output** | PNG of the current angle, start and end frames, WebM of a move, storyboard PNG, prompt text in English and Korean |
| **Keep** | Saved angles, saved moves, a shot list, and a scene code you can paste on another device |

## See it

Every clip below is a move from the Moves tab, shown through the tool's own camera.

| | |
|---|---|
| <img src="assets/orbit.gif" width="320"><br>**Drone orbit**: circle the subject while rising | <img src="assets/vertigo.gif" width="320"><br>**Dolly zoom**: move in while widening the lens |
| <img src="assets/whip.gif" width="320"><br>**Whip pan** with a custom speed curve: slow, very fast, slow | <img src="assets/rack.gif" width="320"><br>**Rack focus**: depth of field shifts from near to far |
| <img src="assets/pushfish.gif" width="320"><br>**Slow push-in** with a fisheye lens | <img src="assets/light.gif" width="320"><br>**Lighting presets**: Rembrandt, rim, low-key, neon, golden hour, silhouette |

<p>
  <img src="assets/desktop.png" width="520" alt="Desktop layout">
  <img src="assets/mobile.png" width="200" alt="Mobile layout">
</p>
<p>
  <img src="assets/fisheye.png" width="360" alt="Fisheye view">
  <img src="assets/dof.png" width="360" alt="Depth of field">
</p>

## How to use

1. **Set the starting angle.** Drag in the preview, or use the layout map and sliders on the Scene and Camera tabs.
2. **Pick a move.** On the Moves tab choose a preset, mix moves, or build your own. A move starts from the current camera position.
3. **Adjust the speed.** Set the length and the speed curve, and press Play to check it.
4. **Export.** Save the angle, the start and end frames, or a video of the move. Copy the prompt text from the Save tab.

## Using it with AI video tools

The tool does not generate video itself. It gives you things to feed into a video model:

- **Prompt text** describing the shot (angle, shot size, lens, depth of field, light, camera move), in English or Korean, for video or for still images.
- **Start and end frames** as PNG, for tools that take a first and last frame.
- **A WebM clip** of the move, for tools that accept a reference video.

Tools differ in what they accept, so check each one.

## Run it

Open `index.html` in a browser. To serve it locally:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

three.js is loaded from a CDN, so you need an internet connection the first time.

## Publish your own copy

This repo includes a GitHub Pages workflow. In the repository settings, set Pages to deploy from GitHub Actions and push to `main`.

## Notes

- Saved angles, moves, shots and language are stored in your browser's local storage on that device. Use a scene code to move them to another device.
- Recording a move needs a browser with `MediaRecorder` and WebM support (recent Chrome and Edge work; Safari may not).
- The mannequins are simple shapes. They stand in for people so you can judge framing, not appearance.

## Credits

Built with [three.js](https://threejs.org) (MIT).

## License

MIT. See [LICENSE](LICENSE).
