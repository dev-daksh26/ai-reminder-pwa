# AI Reminder PWA

A browser-based reminder application that supports installable PWA behavior and local notifications.

## Run locally

```bash
python -m http.server 8000
```

Open `http://localhost:8000`, add a reminder, and enable browser notifications when prompted.

## Project structure

- `index.html` - Application interface
- `app.js` - Reminder and notification logic
- `styles.css` - Main styling
- `manifest.json` - PWA metadata
- `service-worker.js` - Offline support
- `jai_assistant.py` - Separate voice-assistant experiment
- `assets/` - Images and video experiments

## Contributing

Test notification behavior in a supported browser, preserve offline support, and keep Python experiments separate from browser assets.
