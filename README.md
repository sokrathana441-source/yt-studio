# YT Studio — Video & MP3 Converter

## Included
- `index.html`: responsive dark web app
- `manifest.webmanifest` and `sw.js`: installable PWA shell

## Run
Serve this folder over HTTPS (or localhost). Open `index.html` through a local web server; module imports and service workers may not work from `file://`.
You can host the files on GitHub Pages or another static HTTPS host.

## Features and limitations
- Converts user-selected local audio/video files to MP3 in the browser using FFmpeg.wasm.
- Lets users preview a YouTube URL with the official embedded player.
- Does not download or extract audio/video streams from YouTube. Use YouTube's official offline/download options where available, or convert files you own or are authorized to use.
- FFmpeg.wasm is loaded from jsDelivr, so the first conversion requires internet access and a compatible browser. Large files may exceed available phone memory.
- Android packaging (APK) requires a wrapper project such as Capacitor or Android WebView and a signing/build environment; this folder is the web/PWA base.
