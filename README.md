# MP3 Player Web App

A simple web-based MP3 player that fetches and plays audio files from online URLs.

## Features

- Fetch and play MP3 files from URLs
- Full playback controls (play, pause, stop)
- Interactive progress bar with seek functionality
- Volume control
- Clean, modern UI
- Responsive design

## Usage

1. Open `index.html` in a web browser
2. Click "Load Audio" to fetch the MP3 file
3. Once loaded, use the play/pause/stop controls
4. Adjust volume with the slider
5. Click on the progress bar to seek to different positions

## Current MP3 URL

The app is currently configured to play:
- **Title**: Victory over Death
- **URL**: https://www.dhammatalks.org/Archive/y2025/251031_Victory_over_Death.mp3

## Customizing

To play a different MP3 file, edit the `MP3_URL` constant in the JavaScript section of `index.html`:

```javascript
const MP3_URL = 'https://your-mp3-url-here.mp3';
```

## Technical Details

- Pure HTML/CSS/JavaScript (no dependencies)
- Uses HTML5 Audio API
- Works in all modern browsers
- CORS-friendly (works with publicly accessible MP3 URLs)

## Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Any modern browser with HTML5 audio support
