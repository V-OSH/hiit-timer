# HIIT Timer

A simple and effective Progressive Web App (PWA) for High-Intensity Interval Training.

## Features

- Circular progress ring with smooth animation
- Four timer states: Ready → Work → Rest → Complete
- Audio notifications using Web Audio API
- Customizable settings:
  - Work Time (5-300 seconds)
  - Rest Time (5-300 seconds)
  - Rounds (1-20)
- Preset management with built-in Tabata mode
- LocalStorage for persisting settings and presets
- Offline-capable PWA
- Dark theme optimized for workout use

## Quick Start

Simply open `index.html` in a web browser, or serve it locally:

```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx serve .
```

Then visit `http://localhost:8000`

## PWA Installation

This app can be installed as a standalone app on mobile devices:

1. Open in mobile browser
2. Tap "Add to Home Screen" or "Install App"
3. Works offline once installed

## Usage

1. **Start**: Press the play button to begin
2. **Pause**: Press pause to temporarily stop
3. **Reset**: Press reset to return to initial state
4. **Settings**: Configure Work Time, Rest Time, and Rounds
5. **Presets**: Select from built-in Tabata or save custom presets

## Tech Stack

- Pure HTML/CSS/JavaScript
- No frameworks or build tools required
- Google Fonts (Oxanium)
- Lucide Icons
- Web Audio API for sounds

## License

MIT License - see LICENSE file for details

## Contributing

Contributions welcome! Please read CONTRIBUTING.md for guidelines.