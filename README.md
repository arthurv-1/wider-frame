# Wider Frame

A web page that measures the person in a photo and digitally changes their shoulders, clavicles, torso length, arms and jaw.

- Body and face points come from Google's MediaPipe models, running in the browser.
- The warp runs in WebGL. Photos are processed on the device and are not uploaded.
- Everything is in `index.html`; there is no build step.

Run it locally with `python -m http.server 8417 --bind 127.0.0.1`, then open http://localhost:8417.

For adults editing their own photos. Results are digital edits, not predictions of training results.
