# Gestura

Gestura is a browser based presentation studio for hands free presenting. Open a PDF, PowerPoint deck, or a set of images, then navigate and annotate with a webcam or keyboard.

## Run locally

```sh
npm install
npm run dev
```

## Build

```sh
npm run build
npm run preview
```

## Files and privacy

PDF pages, PowerPoint slide XML and images, and annotations are processed in the browser. Nothing is uploaded. Camera use is optional and starts only after permission; MediaPipe Hands tracks gestures locally. Gestura uses PDF.js and JSZip for document parsing.

## Controls

- Open palm: next slide
- Closed fist: previous slide
- Two fingers raised: draw while the gesture is held
- Point with your index finger: laser pointer
- Arrow keys and Space: navigate
- `1`–`5`: select a toolbar tool
- `F`: full screen
