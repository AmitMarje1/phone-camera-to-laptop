# Handoff: Phone Camera → Laptop over USB (scrcpy)

## Goal
Take the phone's camera feed and send it to a laptop through a USB cable.

**Requirements**
- Feed must be raw and unfiltered (no beauty filters or effects on the displayed stream)
- Fastest and easiest route preferred

## Decision
Use **scrcpy** only. No custom app or website is being built.

## Assumptions
- Phone is **Android 12 or newer** (camera streaming needs it; not yet confirmed)
- Laptop runs Windows or Linux
- "Raw" is read practically as: no filters, high-quality compression. True uncompressed 1080p30 is ~1.5 Gbps, more than USB 2 can carry, so every USB streaming method compresses somehow.

---

## Steps

### 1. Phone setup
1. Settings → About phone → tap **Build number** 7 times (unlocks Developer options)
2. Settings → System → Developer options → enable **USB debugging**
3. Confirm the phone runs Android 12 or newer

### 2. Laptop setup
- **Windows:** `winget install scrcpy`, or download the zip from github.com/Genymobile/scrcpy/releases (includes adb)
- **Linux:** the `apt` version is often too old and lacks camera support; use the GitHub release or `sudo snap install scrcpy`

### 3. Connect
1. Plug in with a **data** cable (some cables are charge-only)
2. Set USB mode to File transfer if asked
3. Tap **Allow** on the "Allow USB debugging?" popup (tick "Always allow")
4. Verify in a terminal:
   ```
   adb devices
   ```
   The device ID should show `device` next to it. `unauthorized` means accept the popup on the phone; an empty list means try another cable or port.

### 4. Start the camera feed
```
scrcpy --video-source=camera --camera-facing=back
```
List supported camera sizes, then pick one:
```
scrcpy --list-cameras
scrcpy --video-source=camera --camera-facing=back --camera-size=1920x1080
```
Stop with Ctrl+C in the terminal.

---

## Troubleshooting
| Problem | Fix |
|---|---|
| `adb: not found` | adb isn't in PATH; run commands from inside the unzipped scrcpy folder |
| `adb devices` empty | Try another cable or port; use a data cable; set USB mode to File transfer |
| `unauthorized` | Accept the USB debugging popup on the phone |
| scrcpy has no camera option | scrcpy version too old, or phone below Android 12 |
| Lag | Lower `--camera-size` |

## Open questions
- Android or iPhone? (Everything above assumes Android.)
- Windows or Linux on the laptop?

## Next steps
1. Run steps 1 to 4 end to end and confirm the feed appears
