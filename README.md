# Salsa Kings DJ Cutter

A browser-based DJ cutter and music player, built for cutting dance tracks
down to the part that matters — intro, break, ending — and joining pieces
into a finished cut you can play in class the same night.

**Public, let the world build.** Ideas, issues and pull requests are welcome.

![The two-deck cutter](docs/cutter.png)
![The player and Finished Lab Cuts](docs/player.png)

*(Screenshots use demo track names — no music library is included in this repo.)*

## What it does

### The Lab (cutter)
- **Two decks** — load a first file and a second file, each with its own waveform
- **Exact trims** — drag the markers or type start/end times to a tenth of a second, with ±0.5s nudges
- **Play Through** — hear the first piece roll straight into the second, looping, and tweak either trim live; changes apply on the next pass
- **Join Both** — render the joined piece at the bottom, preview it, name it, then save it into the player
- **Fades** — fade in/out per deck and on the joined piece (0.5–8s)
- **Crossfade + normalize** at the join point, per-deck volume, trim silence
- **Sound effects** — 14 built-in effects (air horn, glass crash, applause, drum roll, record scratch, and more) placeable at the beginning, the join point, or the end
- **Your own effects** — upload a screen recording or any audio/video file, trim it, and drop it into the piece
- **Auto cutter finder** — finds the loudest section of a track for a fast first cut
- **Universal scroller** — a fixed scrub bar with −15s/+15s and pause whenever anything is playing, in the player or the Lab
- **Share any file** — share button on every song and on a joined piece, sends the actual MP3
- **Finished Lab Cuts** — saved joins land in their own folder automatically

### The player
- Library search across title, filename, folder, notes and tags
- Playlists/folders, shuffle, play-all-shown, seek, −15s/+15s
- Volume control and a speed lever (0.5×–2.0×)
- BPM display with a free in-browser analyzer (never guessed)
- Offline download for class nights with no signal
- One clean color scheme: dark charcoal, white, gold — red only where it matters

Everything runs client-side with the Web Audio API. Joins are rendered in
the browser and encoded to MP3 (lamejs) before upload.

## How to run it

This is a single-file [Cloudflare Worker](https://workers.cloudflare.com/).
You bring your own catalog/media backend — no music, accounts or keys are
included in this repo.

```bash
npm install -g wrangler   # or use npx wrangler
cp wrangler.example.toml wrangler.toml
# edit wrangler.toml: your account id + your own KV namespace id
npx wrangler kv namespace create MUSIC_PLAYER_KV
npx wrangler deploy
```

Configuration (Worker vars/secrets — never commit real values):

| Name | What it is |
|---|---|
| `MEDIA_BASE_URL` | Base URL of your own media host serving the audio files |
| `STREAM_GATE_URL` | Optional streaming gateway for queued video audio |
| `STREAM_GATE_TOKEN` | Secret token for that gateway (`wrangler secret put`) |

The content service endpoints in `src/index.js` point at
`your-content-service.example.com` placeholders — replace them with your
own catalog API (list tracks, serve media, accept uploads), or adapt the
fetch calls to your storage of choice (R2, S3, a home server, …).

For local development: `npx wrangler dev`.

## Roadmap ideas — help build it

Open an issue or PR for any of these, or bring your own:

- [ ] Multi-piece timeline (3+ decks / drag pieces on a timeline)
- [ ] Beat-grid snapping — trims that land exactly on the beat
- [ ] Persistent custom sound-effects library (survives reload)
- [ ] Waveform zoom for surgical cuts
- [ ] Loop a section and record a voice-over/count-in on top
- [ ] Batch export (MP3/WAV/FLAC) and loudness (LUFS) targeting
- [ ] Keyboard shortcuts for desktop editing
- [ ] A standalone static build (no Worker) using local files only
- [ ] Tests for the render/join math
- [ ] Split `src/index.js` into modules without breaking the single-deploy simplicity

## Contributing

1. Fork, branch, make your change.
2. Keep it dependency-light and free to run — this tool lives on free tiers.
3. Never commit keys, tokens, personal data or music files.
4. Open a PR describing what changed and how you tested it on the real surface.

## License

MIT — see [LICENSE](LICENSE). Copyright (c) 2026 Ralph Valle (Salsa Kings).
