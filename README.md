# Sony ILCE-5000 (a5000) — USB & WiFi capture research

What this camera can and cannot do for stills and video over USB/WiFi, with the
firmware evidence behind each answer, plus working tools.

Tested against a real ILCE-5000 (USB `054c:094f`, system firmware 1.00; the
camera reports `DeviceVersion "1.0"` and its JPEGs carry `ILCE-5000 v1.00`).
1.10 is the latest official update.

## Results

| Capability | Verdict | Basis |
|---|---|---|
| **USB video** (UVC / webcam / PC-Remote liveview) | **No** | single PTP interface, no UVC descriptors, no video-class code in firmware |
| **USB stills** (shutter release + download) | **Yes** | verified on hardware, 5456×3632 JPEG (~6 MB), ~13 s/shot incl. the 3.5 s save wait and a 5 s 4 KiB download; a stalled attempt retakes |
| **WiFi liveview + stills** | **Yes, preview quality** | Camera Remote API served by the Smart Remote Control app (Wi-Fi Direct) |
| **WiFi remote control over an existing access point** | **No** | remote path is Wi-Fi Direct only; the radio cannot be station and group owner at once |
| **Real video at all** | **HDMI + capture card** | non-clean by default; clean 1080p is reachable via a settings-memory write |
| **Remote power on** | **No** | nothing listens when the body is off: no bus device, no radio, no wake source |
| **Remote power off** | **PTP: no. MTP: likely** | PTP has no power op and rejects `0x9280`; the MTP ext-cmd channel carries `ExtBackupCommunicator_ForcePowerOff`, unverified here — [docs/power.md](docs/power.md) |

USB stills are the usable path on this body. `tools/sony_usb.py` does it with
`pyusb` only — no Sony software, no libgphoto2.

## Why USB video is impossible here

* USB descriptors: one interface, class 6/1/1 (PTP), two bulk + one interrupt
  endpoint, one alternate setting. No isochronous endpoints.
* Decrypted firmware (see [docs/firmware.md](docs/firmware.md)) ships
  `usbg_stillimage`, `usbg_storage`, `usbg_sen`, `usbg_buspower` — and no
  `uvcvideo`, `g_webcam`, `videodev`, or any V4L2 module.
* The string `uvc` does not occur anywhere in the decrypted tree.
* In PC Remote mode the camera advertises 16 PTP operations
  (`0x1001`–`0x100a`, `0x101b`, `0x9201`, `0x9202`, `0x9205`, `0x9207`,
  `0x9209`). None of them returns a frame.
* Sony's own *Imaging Edge Webcam* supported list starts at ILCE-5100.

The a5000's object layer also lacks the liveview command set its sibling has:

| Model | FW | `libObj.so` | `CommandLiveView*` | Imaging Edge Webcam |
|---|---|---|---|---|
| ILCE-5000 (`0x41030012`) | 1.10 | 15.6 MB | absent | ✖ |
| ILCE-6000 (`0x41030035`) | 3.21 | 17.4 MB | absent | ✖ |
| ILCE-5100 (`0x42030036`) | 3.10 | 16.4 MB | present | ✔ |

## USB stills — how it works

```
OpenSession
SDIO_Connect 1 → 2 → SDIO_GetExtDeviceInfo(0x012c, 1) → 3    (ext info exactly once)
SDIO_ControlDevice 0xd2c1 (half press) / 0xd2c2 (full press), 2 = press, 1 = release
wait for event 0xc201 ObjectAdded  → handle 0xffffc001 (RAM buffer)
wait for the 0xc203 save events to stop (2 s of silence) + 1.5 s margin
GetPartialObject 0x101b in 4 KiB chunks (larger sizes abort)
```

The same sequence is what Remote Camera Control 3.8 sends; see
[docs/rcc.md](docs/rcc.md) for the disassembly evidence.

Quirks that make or break it on this body:

* `GetObject` (0x1009) is **stalled** for RAM handles even when `0xd215`
  reports `0x8001` — use `GetPartialObject`.
* **The download chunk is capped at 4 KiB.** 4 KiB completes; 8 KiB aborts
  at offset 16384; 64 KiB aborts somewhere in the first 192 KiB (`Errno 5` on
  the data phase). This is not a save-timing artifact: 64 KiB also failed
  after the save events had been quiet for 2 s plus a 5 s settle, and the
  abort is unrecoverable in-session (clearing the halt turns `Errno 5` into a
  5 s timeout). `--chunk` defaults to 4096; that is what makes a fresh
  checkout work on the first shot.
* The handle is announced **before** the object is readable. `GetObjectInfo`
  answers `OK` with an empty data phase until the object is registered, and a
  `GetPartialObject` issued too early aborts the bulk-IN data phase
  (`Errno 5`); the firmware then drops off the bus and re-enumerates as
  `054c:07c6` (mass storage/MTP).
* **The save end is visible as event silence.** `ObjectAdded` fires while the
  JPEG is still being written, and the camera keeps emitting `0xc203`
  property-change events until it is done. Reading in that window is what
  aborts the transfer; once the events stop the object is complete and the
  4 KiB download runs (~5 s for a 6 MB JPEG). The tool waits for 2 s of
  silence (`--quiet-time`) plus a 1.5 s margin (`--settle`).
* **`SDIO_GetExtDeviceInfo` (0x9202) must be sent once per connect.** The
  first handshake after a power cycle returns the vendor-code list (protocol
  `0x00c8` = 2.0); every later handshake returns an empty `OK`. Repeating the
  request hangs the PTP link until the camera is power cycled — this is why
  the tool no longer retries it.
* `0xd215` is not a usable completion signal here: it reads `0` → `1` → `0x8001`
  and is already `0x8001` when `ObjectAdded` fires, roughly 2 s before the
  object starts answering reads. Reading it means a `0x9209` dump, and issuing
  those during or right after a capture correlates with the camera vanishing
  from the bus — the capture path never does.
* One PTP session per **burst**, not per shot: closing and re-opening between
  shots wedges the SDIO layer (`GetExtDeviceInfo` times out, the 0x9209 dump
  comes back empty) and only a replug clears it. A release inside an open
  session occasionally loses its `ObjectAdded` event; the tool then reconnects
  and re-releases instead of downloading a stale RAM object.
* `usb.reset()` is **not** a recovery path on this body: the camera
  re-enumerates as `054c:07c6` (mass storage/MTP), and only a replug or a
  trip through *USB Connection → PC Remote* brings PTP back. `--hard-reset`
  opts into it; the default recovery is CloseSession + re-claim + fresh
  session.
* `GetDevicePropDesc` (0x1014) stalls and `SetDevicePropValue` (0x1016) is not
  advertised, so settings cannot be read or changed over this interface;
  everything comes out of the 0x9209 dump instead.

## WiFi — what the API gives you

Camera: *Menu → Application List → Smart Remote Control* (or *Wi-Fi → Ctrl w/
Smartphone*). The camera becomes an access point at `192.168.122.1:8080`:

```bash
tools/sony_wifi.py info
tools/sony_wifi.py live --mjpeg 18088     # http://localhost:18088/  (OBS, ffmpeg)
tools/sony_wifi.py still --out shot.jpg --half-press
```

The API is JSON-RPC over HTTP (`POST /sony/camera`). Liveview is a raw TCP
stream of JPEGs: 8-byte header, 128-byte payload header (magic `0x24356879`,
3-byte big-endian size), JPEG, padding. It is the preview pipeline: roughly
640×360, a few fps — framing, not delivery.

`startRecMode` is required first on this generation, then `getEvent` until
`cameraStatus == "IDLE"`.

### Infrastructure (AP) mode does not serve the API

Firmware evidence (`init.rc`, libraries):

* station mode exists (`wpa_supplicant`, `dhcpcd_ath0`, UI strings for AP
  selection/auth failures) — it is used by "Send to Computer" and DLNA;
* remote control runs as Wi-Fi Direct group owner
  (`libGOConnectionManager.so`: `StartGO`/`StopGO`; `p2pif_name ath1`);
* `wlan.com.sony.wifi.dual_if 0` and `wlan.com.sony.wifi.concurrent 0` — one
  radio mode at a time;
* `orb-server` is started on demand by `bin/WebApiLauncher.sh`
  (`orb-server -f /usr/share/network/remotecontrol -p 10000`), not at boot.

So while the camera sits on your access point, nothing listens on `:8080`,
and the `DIRECT-…:ILCE-5000` AP is not up either. Corroborated by a full sweep
of the LAN (254 hosts, ports 8080/80/1900) plus SSDP.

## Android userland: an app *can* read liveview

The firmware's own framework exposes the preview pipeline to PMCA apps —
`CameraEx` (preview, JPEG listener) and `CameraSequence` (`startPreviewSequence`,
`getPreviewSequenceFrames(int) → DeviceMemory[]`, `DeviceBuffer.read(ByteBuffer)`,
plus `JPEG_COMPRESS_*` options). That is how PMCADemo/PMCA-HDMICam put the
preview on screen, and it is enough for an app to encode frames and serve them
over WiFi.

Over USB it changes nothing: an app cannot add a gadget function or answer PTP,
so the port stays stills-only.

Details, class/method table and a code sketch: [docs/android-api.md](docs/android-api.md).

Power control has its own page: [docs/power.md](docs/power.md) — why there is no
remote "on", why PC Remote PTP cannot switch the body off, and the one MTP
extended command that might (unverified on this body).

## Existing software, tested

| Project | Result on ILCE-5000 |
|---|---|
| libgphoto2 2.5.34 (`gphoto2`) | detects the body, `capture()` fails after ~36 s |
| Remote Camera Control 3.8 (Sony) | protocol recovered by disassembly; see [docs/rcc.md](docs/rcc.md) |
| pysonycam (olkham) | rejects auth: wants SDIO protocol 3.0 (`0x12c`), camera reports `0xc8` |
| Sony Camera Remote SDK / Command | current models only |
| Sony-PMCA-RE / PMCA-RE RELOADED | apps/settings/firmware, not capture |

libgphoto2's Sony capture sequence is the same one reimplemented here — its
`camera_sony_capture` also waits for `0xd215 >= 0x8000` and drains a stale
`0x8001` RAM object first. What differs on this body is the transport: `0x1014`
stalls (properties come from `0x9209`), `GetObject` stalls (4 KiB
`GetPartialObject` chunks), and a USB reset costs the camera's PTP
personality.

## Tools

| File | Purpose |
|---|---|
| `tools/sony_usb.py` | USB still capture (verified), multi-shot, half-press |
| `tools/sony_wifi.py` | WiFi liveview (MJPEG/ffmpeg), stills, subnet scan, info |
| `tools/mock_camera.py` | protocol-faithful fake camera for testing the WiFi client |
| `tools/ptp_probe.py` | PTP `GetDeviceInfo` dumper (uses `pyusb`) |
| `tools/ptp_sdio.py` | Sony SDIO capability queries |

```bash
python3 -m pip install pyusb

# USB (camera: Menu → Setup → USB Connection → PC Remote)
python3 tools/sony_usb.py info
python3 tools/sony_usb.py capture --out shot.jpg --focus
python3 tools/sony_usb.py capture --out shot.jpg --count 5 --interval 2
python3 tools/sony_usb.py capture --out shot.jpg --attempts 3
```

Each shot is one PTP session. `--settle N` is the pause between the announced
object and the first read — too short and the camera aborts the transfer and
drops off the bus. `--attempts N` reconnects (CloseSession + fresh session) and
releases the shutter again if no object appears or the transfer aborts.
`--hard-reset` adds a USB reset to that recovery, which drops the camera into
mass-storage/MTP until it is replugged — it exists for when a soft re-attach
cannot clear a wedged endpoint, not as a default.

USB node permissions:

```bash
echo 'SUBSYSTEM=="usb", ATTR{idVendor}=="054c", MODE="0666"' \
  | sudo tee /etc/udev/rules.d/90-sony-camera.rules
sudo udevadm control --reload-rules && sudo udevadm trigger
```

## Reproducing the firmware analysis

See [docs/firmware.md](docs/firmware.md): official updater → carve the UFU
container → `fwtool.py unpack` (crypter `CXD90014`) → grep. No Sony binaries
or keys are distributed here; only the procedure and the findings.

## Notes / caveats

* This camera has been superseded by later bodies that do UVC or PC-Remote
  liveview; nothing here changes what the a5000 itself implements.
* Movie recording through the remote app is disabled for this model in
  `SmartRemote`'s `ModelInfo.isMovieRecSupported()`; liveview and stills are
  unaffected. Renaming the model ID in settings memory only lifts that
  app-level gate.
* Legal: reverse engineering for interoperability, on hardware we own. Sony
  firmware remains Sony's property.

## Session archives

The full working session that produced this repository — 786 transcript
entries, every tool/background-job log untruncated, plus a standalone
`viewer.html`:

**[session/ilce-5000-research-session.zip](session/ilce-5000-research-session.zip)**

The follow-up session that made the USB capture reliable on hardware — the
`0xd215` timing, the abort/halt cycle, the mode flips, the firmware
`libptp.so` / `usbg_stillimage.ko` read and the retry design (693 entries):

**[session/ilce-5000-usb-capture-session.zip](session/ilce-5000-usb-capture-session.zip)**

The third session reverse engineered Sony's Remote Camera Control 3.8 and
turned the results into the final protocol fixes (single `0x9202`, save-event
quiescence, 64 KiB reads), with the installer/MSI/CAB extraction and Ghidra
decompilation trail (772 entries):

**[session/ilce-5000-rcc-protocol-session.zip](session/ilce-5000-rcc-protocol-session.zip)**

The fourth session measured the `GetPartialObject` chunk boundary on hardware
and replaced the shipped 64 KiB default — which aborts in the first 192 KiB no
matter how long the camera is left to save — with the 4 KiB cap, verified it
from a clean checkout and a fresh agent session, then worked out the power
question that became [docs/power.md](docs/power.md) (307 entries):

**[session/ilce-5000-chunk-cap-session.zip](session/ilce-5000-chunk-cap-session.zip)**

All exported with the omp `export_session_archive` plugin. Camera serial
number, USB serial, LAN MAC addresses, local usernames, home paths, host names,
filesystem UUIDs, API tokens and the author's email addresses are redacted;
nothing else was altered.

## License

MIT — see [LICENSE](LICENSE).
