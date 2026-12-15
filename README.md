# MP3-player
I've been recently playing my music on youtube music and spotify and there's so many ads, so I want to download my music and play it independently and offline on this MP3 player. This project is also a submission to Hackclub's Fabricate YSWS.

I've chosen not to do a custom PCB. I had actually started a custom pcb design but realised that I needed the module version of the parts in my BOM. Having modules saves a bunch of hassle and reduces the BOM significantly. I cannot find reliable footprints and symbols for the modules of say for example, the dac (PCM5102A) (everything will be inside the case anyway). This is why I did not choose a custom pcb.

This left me with just the case and firmware to design:

<img width="1919" height="1079" alt="Screenshot 2026-12-13 184943" src="https://github.com/user-attachments/assets/6ede7d83-c854-440d-b612-457877d0a1cc" />

<img width="1919" height="1079" alt="Screenshot 2026-12-13 184949" src="https://github.com/user-attachments/assets/4e54fdbd-c2e9-48fb-bb04-fcfcbbc68f7e" />

<img width="1919" height="1079" alt="Screenshot 2026-12-04 155639" src="https://github.com/user-attachments/assets/d3567f30-4493-4a36-94e9-7172d1634047" />

## SD card

FAT32, 8-32 GB.

```
/music/            *.mp3, subfolders up to 3 deep
/playlists/        *.m3u or *.m3u8
```

An `.m3u` is one file per line, full path (`/music/Album/01 Song.mp3`) or
relative to the playlist file (`../music/Album/01 Song.mp3`). Lines that start
with `#` and paths that do not exist are skipped.

File names are the song titles, so name them well. A leading track number
(`03 - Name`, `03_Name`) is removed for the display.

## Controls

| On the player screen | |
|---|---|
| turn | volume |
| turn while paused | seek, 5 s per step |
| hold + turn | next / previous track |
| click | play / pause |
| long press (0.6 s) | open the menu |

| In the menu / lists | |
|---|---|
| turn | move the selection |
| click | select, open, or change the value |
| long press | back one level |

Root menu: **Songs**, **Playlists**, **Settings**, **About**.
Settings: output (Wired / Bluetooth), repeat (Off / All / One), shuffle,
rescan card, battery voltage.

The mode, volume, repeat and shuffle are saved in flash (NVS) and survive a
power cycle.

## How it works

- One MP3 decoder (Helix) feeds two sinks. **Wired**: I2S to the PCM5102A at
  the file's own sample rate. **Bluetooth**: decoded PCM goes into a 0.37 s
  ring buffer that the A2DP source pulls from, so the SD card is never touched
  from the Bluetooth task.
- Volume is a software gain on the PCM, before either sink, so it works the
  same on both outputs and never clips (0-100 %, about -40 dB to 0 dB).
- Switching output restarts the current track at the same position.

| File | Job |
|---|---|
| `src/main.cpp` | controller: track list logic, end of track, loop |
| `src/audio.cpp` | Helix decode, I2S output, A2DP source, ring buffer |
| `src/media.cpp` | SD scan, `.m3u` playlists, queue |
| `src/ui.cpp` | OLED screens, encoder event handling |
| `src/encoder.cpp` | quadrature ISR, click and long press |
| `src/settings.cpp` | NVS storage |
| `src/power.cpp` | battery divider on IO34 |
| `src/config.h` | pin map, constants |

## Known limits

- **MP3 only** (MPEG-1/2 layer 3, 8-48 kHz). Helix gives no AAC, FLAC or Ogg.
- **44.1 kHz files are the safe choice.** A2DP fixes the stream at 44.1 kHz, so
  a 48 kHz file plays fast over Bluetooth. Over the wire the I2S clock follows
  the file.
- No ID3 tags: the title is the file name.
- 400 songs maximum in the scan (raise `MAX_SONGS` in `config.h`).
- If the knob turns the wrong way, set `ENC_DIRECTION` to `-1`; if one detent
  moves two items, set `ENC_STEPS_PER_DETENT` to `4`.
- Switching output at runtime stops and restarts the Bluetooth stack. If a mode
  change ever leaves it silent, power-cycle the player; the saved setting is
  applied at boot.
- The battery percentage is a rough map of 3.2-4.15 V. Calibrate with a
  multimeter if you care about the number.


