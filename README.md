<div align="center">

# ASCII Portrait

### A living portrait, rendered one character at a time.

Turn a photo—or your camera feed—into a colorful, animated ASCII portrait. Follow the eyes, trigger effects, switch glyph styles, and capture the result, all from a single self-contained HTML file.

[![Stars](https://img.shields.io/github/stars/Punitpritam788/Ascii_portrait?style=for-the-badge&logo=github&label=Stars)](https://github.com/Punitpritam788/Ascii_portrait/stargazers)
[![Forks](https://img.shields.io/github/forks/Punitpritam788/Ascii_portrait?style=for-the-badge&logo=github&label=Forks)](https://github.com/Punitpritam788/Ascii_portrait/forks)
[![Issues](https://img.shields.io/github/issues/Punitpritam788/Ascii_portrait?style=for-the-badge&logo=github&label=Issues)](https://github.com/Punitpritam788/Ascii_portrait/issues)
[![Last commit](https://img.shields.io/github/last-commit/Punitpritam788/Ascii_portrait?style=for-the-badge&logo=github)](https://github.com/Punitpritam788/Ascii_portrait/commits/main)

[![HTML](https://img.shields.io/badge/HTML5-single--file-orange?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS](https://img.shields.io/badge/CSS3-embedded-blue?style=flat-square&logo=css3&logoColor=white)](https://developer.mozilla.org/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-yellow?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![No build step](https://img.shields.io/badge/build-none-brightgreen?style=flat-square)](#-quick-start)

[Explore the code](index.html) · [Report a bug](https://github.com/Punitpritam788/Ascii_portrait/issues/new) · [Request a feature](https://github.com/Punitpritam788/Ascii_portrait/issues/new)

</div>

---

## What is this?

**ASCII Portrait** is an interactive portrait experience built as a single `index.html` file. It converts image content into a live character-based canvas, then layers on animated eyes, color, pointer interactions, and optional camera, microphone, and motion inputs. Its dramatic Kira-inspired intro and Rage Mode give the portrait a little personality beyond a static filter.

No package manager, framework, or build pipeline is needed. Open the page in a modern browser and start experimenting.

## Features

- **Animated ASCII portrait** with colorful rendering, blinking, and eyes that track your pointer.
- **Kira Laugh intro** with an animated loading screen, optional sound, and a skip control.
- **Rage Mode** for a dramatic idle-error-to-anger visual sequence.
- **Interactive effects** including click ripples, pointer-driven effects, and swipe trails.
- **Five glyph styles:** ASCII, Binary, Katakana, Blocks, and Braille.
- **Appearance controls** for color palette, character density, blink timing, and gaze sensitivity.
- **Bring your own image:** upload or drop a photo, then tap the eyes to calibrate gaze and blinking (or use Auto-Center).
- **Live camera mode** to render a selfie camera feed as ASCII.
- **Microphone-reactive mode** for audio-responsive animation.
- **Gyroscope gaze** on supported devices for tilt-controlled eye movement.
- **Capture and share:** save a PNG, record a 10-second WebM/MP4 clip when supported by the browser, or copy the current frame as raw ASCII text.
- **Mobile-friendly controls** with touch support, responsive layout, safe-area spacing, and fullscreen mode.
- **Embedded assets:** images and audio are included in the HTML, so there are no asset folders to manage.

## Quick start

### Option 1: Open the file

1. Download or clone this repository.
2. Open `index.html` in a recent browser.
3. Use the menu button in the upper-left corner to open the controls.

```bash
git clone https://github.com/Punitpritam788/Ascii_portrait.git
cd Ascii_portrait
```

Then open `index.html` in your browser. For local development, you can also serve the folder with any static HTTP server. No dependencies or build command are required.

### Option 2: Run it from a static host

Deploy the repository as a static site using GitHub Pages or another static hosting provider. The entry point is `index.html`; there is no compilation step. Camera, microphone, and motion APIs generally require a secure context (HTTPS, or localhost during development) and user permission, so use HTTPS when testing those features on a hosted site.

## How to use

1. **Start the portrait:** wait for the intro, tap **Tap for Laugh Sound** to enable the sound experience, or choose **Skip to ASCII**.
2. **Look around:** move your pointer over the portrait. Click for a ripple; on touch devices, drag or swipe to interact.
3. **Open the controls:** tap or click the hamburger menu. Choose a glyph set, palette, detail density, blink behavior, gaze sensitivity, or visual effect.
4. **Try your own photo:** choose **Use Your Photo**, select an image, then tap the left eye, right eye, and mouth when prompted. Use **Auto-Center** if you want to skip manual calibration.
5. **Try optional inputs:** enable **Live Cam**, **Mic React**, or **Gyro Gaze** and grant the relevant browser permission when prompted.
6. **Save your creation:** use **Save PNG**, **Record 10s**, or **Copy ASCII**. Recording format support depends on the browser and device.

## Controls at a glance

| Control | What it does |
| --- | --- |
| Kira Laugh | Replay the intro sequence and sound experience |
| Rage Mode | Preview the dramatic rage animation |
| Sound | Toggle sound |
| Palette / Blink / Gaze / Density | Adjust the portrait's rendering and motion |
| Glyphs | Cycle through ASCII, Binary, Katakana, Blocks, and Braille |
| FX | Change the interactive visual effect |
| Use Your Photo | Load an image and calibrate its eyes and mouth |
| Live Cam | Use a live selfie-camera feed as the portrait source |
| Mic React | Enable microphone-reactive animation |
| Gyro Gaze | Use supported device motion for gaze input |
| Record 10s / Save PNG / Copy ASCII | Export a short recording, image, or text frame |
| Fullscreen | Toggle fullscreen mode where supported |

## Privacy and permissions

Camera, microphone, and motion features are optional and are off until enabled. Your browser will request permission when a feature needs access. You can deny permission and continue using the portrait's other controls. Camera and microphone behavior is governed by browser security rules and permissions; use a trusted browser and review its site-permission settings if you want to revoke access.

The project includes its default visual/audio assets directly in `index.html`. When you choose your own image or enable a live input, consider the content and permissions involved before using the page on a shared device. This README makes no claim about browser-level storage or permission behavior beyond the features requested by the page.

## Compatibility notes

A recent desktop or mobile browser with HTML canvas support is recommended. The core portrait works without camera, microphone, or motion access. Those optional capabilities vary by browser, operating system, device hardware, and security context; recording formats and fullscreen behavior can vary too. If a feature is unavailable, try a current browser over HTTPS and check the browser's permission settings.

## Built with

- HTML, CSS, and vanilla JavaScript
- HTML Canvas for the rendered portrait and visual effects
- Browser media and device APIs for optional camera, audio, motion, and capture features
- Embedded Base64 image/audio assets for a self-contained page

## Contributing

Ideas, bug reports, and improvements are welcome. To contribute:

1. Open an [issue](https://github.com/Punitpritam788/Ascii_portrait/issues) with a clear description, or fork the project and create a focused change.
2. Test the experience on desktop and mobile, and check optional features separately when the relevant hardware is available.
3. Open a pull request describing what changed and how you tested it.

Because the project is intentionally self-contained, please keep changes easy to run without adding a build step unless there is a good reason.

## Help this project find its audience

If you enjoy the experience, the most useful ways to support it are:

- Give the repository a **star** so more people can discover it.
- Share the repository or a short screen recording with a link back to the project.
- Open an issue with a reproducible bug report or a concrete feature idea.
- Contribute a tested improvement or help someone else get it running.

> Stars and shares help people find the project, but they don't guarantee popularity. A clear demo, useful feedback, and regular improvements help it earn attention over time.

## License

No license file is currently included in this repository. Unless a license is added, copyright remains with the author and reuse may be restricted. Please open an issue or contact the repository owner before redistributing or incorporating the code into another project.

---

<div align="center">

Made with pixels, characters, and a little dramatic flair.

**If you like it, [⭐ star the repository](https://github.com/Punitpritam788/Ascii_portrait).**

</div>
