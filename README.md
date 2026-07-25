# 🔫 guns.lol

A customizable landing page with crosshair, music player, and full visual control.

## 🎯 Features

- **Custom Crosshair** – Color, size, thickness
- **Background** – Any image or color
- **Display Name** – Your chosen name
- **Custom Cursor** – Your own cursor image
- **Music Player** – Song name, label, album art, and audio

## 📁 Files to Replace

Place these files in the root directory:

| File | Description |
|------|-------------|
| `background.png` | Your background image |
| `cursor.png` | Your custom cursor |
| `music_image.png` | Album art / song picture |
| `song.mp3` | Your background music |

## ⚙️ Customization

Open `index.html` and find the `CONFIG` object in the `<script>` tag:

```javascript
const CONFIG = {
    backgroundImage: 'background.png',
    backgroundColor: '#0a0a0a',
    crosshairColor: '#ff0044',
    crosshairSize: 40,
    crosshairThickness: 3,
    displayName: 'YourName',
    nameColor: '#ffffff',
    nameSize: 48,
    nameFont: "'Impact', sans-serif",
    cursorImage: 'cursor.png',
    songLabel: 'Now Playing',
    songName: 'Your Song Name',
    musicImage: 'music_image.png',
    musicFile: 'song.mp3',
};