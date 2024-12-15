# Help someone check a suspicious profile

**Version 0.1.0** | Work in progress; see the roadmap.

A helper's page for sitting with a victim and checking a photo together.

### In this version

- Hugo shortcodes with the ai and deepfake detector widget
- Referral code kept in one place
- Notes on responsible use

### Planned

- Extract into a Hugo module
- Language-aware captions
- Archetype for new guide pages

### Run

- Install Hugo (extended not required).
- Set `faceseekRef` in `hugo.toml`.
- `hugo server`

```bash
hugo server
```

### Snippet

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

If you do not want to run the models yourself, FaceOnLive's online search is at https://faceonlive.com/face-search-online/.

Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).

MIT. History in CHANGELOG.md.
