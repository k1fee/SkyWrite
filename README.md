# Air Pen

Draw in the air. Pinch your thumb and index finger in front of a webcam, and glowing ink follows your hand. Put the browser tab on a projector and the wall becomes your canvas.

## What you need

- A laptop with a webcam and a modern browser (Chrome, Edge or Safari)
- Optional: a projector, to draw on a real wall

## Quick start

```bash
git clone <your-repo-url> air-pen
cd air-pen
python3 -m http.server 8000
```

Open <http://localhost:8000> and allow camera access. The camera starts straight away. Any static file server works; the page only needs to be served from `localhost` or HTTPS for the camera to be allowed.

## Setting up a wall

1. Plug in the projector and make the browser tab appear on it (extend your display, or cast the tab).
2. Press **F** for fullscreen and **H** to hide the controls.
3. Point the webcam at the space where you will stand, so it sees your hand and not the projector beam.
4. If the ink moves the wrong way, press **M** to flip left and right.

## Drawing

| Gesture | Result |
| --- | --- |
| Pinch thumb and index finger | Draw. Release to lift the pen |
| Open hand | Move the cursor without drawing |

## Keys

| Key | Action |
| --- | --- |
| `Shift` (hold) | Draw with the keyboard |
| `Space` | Clear everything |
| `Z` or `Ctrl/Cmd+Z` | Undo the last stroke |
| `C` | Next colour |
| `[` and `]` | Thinner and thicker pen |
| `M` | Flip left and right |
| `V` | Show or hide the camera preview |
| `S` | Save the drawing as a PNG |
| `H` | Show or hide the controls |
| `F` | Fullscreen |

## Project layout

```
index.html     page and controls
css/style.css  styling
js/main.js     camera, hand tracking, gestures, keys and buttons
js/ink.js      stroke storage and drawing
```

Strokes are stored as 0-1 coordinates, so resizing the window or moving to a projector never distorts a drawing.

## Troubleshooting

- **Camera is blocked:** allow it in the address bar's site settings, then press **Try again**.
- **Ink is jittery:** light the room from the front, and keep your hand 0.5 to 2 metres from the camera.
- **Pinch is not detected:** turn your palm toward the camera so both fingertips are visible.

## Credits

Hand tracking by [MediaPipe Hands](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker). This version is a rewrite of the original Air Pen prototype.
