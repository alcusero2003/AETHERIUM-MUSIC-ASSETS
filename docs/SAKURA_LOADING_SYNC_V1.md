# Sakura Eternal — musical loading-scene synchronization v1

## Goal
Build the AETHERIUM loading scene as a night-time Minecraft-inspired imperial Japanese city. The selected MP3 remains the musical reference. The image is the scene foundation; animation layers react to the actual playback position rather than to unrelated random timers.

## Locked visual direction
- Night scene: imperial Japanese rooftops, castle, temples, torii, bridges and cherry trees.
- Imperial red, black, ivory, gold and restrained abyssal violet.
- Sakura petals fall continuously. Music energy changes their density, drift and occasional gusts; petals never stop completely.
- Lanterns and building windows breathe subtly, with stronger but restrained accents on verified beats/downbeats.
- Mechanical gears rotate continuously with occasional musical accents.
- A Minecraft-style locomotive crosses the bridge slowly; smoke and gold particles respond to section changes and selected accents.
- AETHERIUM logo receives one carefully chosen gold reveal.
- Imperial loading bar uses red/violet energy and reports actual client loading progress, never song percentage.

## Audio clock and analysis
1. Analyze the exact MP3 in the asset manifest. Do not estimate BPM, duration or event times by memory.
2. Produce a beat grid, downbeats and section boundaries with an offline audio-analysis tool.
3. Manually review detected events against the track; retain only useful cues.
4. Export verified events to loading/sakura_timeline.json using integer milliseconds from audio start.
5. Runtime reads audio playback position as the master clock. On pause, seek or restart, evaluate the scene at the corresponding position. Never replay a backlog of missed particle events after a hitch.

## Visual response model
- Continuous layer: petals, lantern glow drift, window ambience, gear rotation and locomotive movement.
- Beat: small lantern/window brightness pulse and subtle gear accent.
- Downbeat: coordinated low-amplitude glow and a short petal gust.
- Section transition: blend between calm, normal and energetic profiles over a short easing window.
- Verified accent: optional logo shimmer, locomotive light accent or brief gold particle flourish.
- Avoid strobing, rapid full-screen flashes and excessive bloom.

## Loading progress
The progress bar is driven exclusively by real loading lifecycle/progress callbacks exposed by the target client integration. If the client API does not expose a reliable percentage, use honest staged labels (preparing assets / connecting / entering world) rather than a fabricated numeric percentage.

## Performance and accessibility
- Provide quality profiles: full, balanced and low.
- Low profile reduces particle count, light updates and decorative detail, not synchronization correctness or loading progress.
- Use bounded particle pools; no per-frame world scans or chunk scans.
- Support mute, independent music volume and reduced-motion mode.
- The scene remains coherent with music muted or unavailable; use the monotonic scene clock for ambient animation only.
- Do not block login/loading on optional music analysis or remote downloads. Bundle or cache approved assets.

## Data files
- loading/music_manifest.json: selected asset identity and playback/sync contract.
- loading/sakura_timeline.json: intentionally empty until the exact audio is analyzed and reviewed. Empty is safer than fabricated timestamps.

## Acceptance gates
- Correct MP3 identity/hash is verified before analysis.
- Timeline timestamps are monotonic, in range and manually reviewed.
- Seeking and pause/resume do not desynchronize effects.
- Petals continue during quiet passages.
- Window/lantern intensity follows the verified energy envelope without flicker.
- Loading bar follows real client progress independently of music.
- Full/balanced/low profiles tested; muted and reduced-motion modes tested.
- No claim of in-game completion until tested in the target Minecraft client.