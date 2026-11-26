# Remote power on / off

Short answer: the camera cannot be switched **on** by any host command, and it
cannot be switched **off** in PC Remote mode. The only software path to power
it down runs over the MTP personality (`054c:07c6`), through Sony's extended
command channel; whether the ILCE-5000 implements that one command is
**unverified** — testing it costs a replug and ends with the camera off.

| Route | Power on | Power off | Basis |
|---|---|---|---|
| PC Remote PTP (`054c:094f`) | no | no | 16 advertised ops, none power-related; `SetDevicePropValue` (0x1016) not advertised; `0x9280/0x9281/0x9282` answered with a pipe error |
| MTP (`054c:07c6`) | no | **likely** (`ExtBackupCommunicator_ForcePowerOff`) | `libInfraMtpServer.so` ext-cmd channel, used by Sony-PMCA-RE |
| WiFi Camera Remote API | no | no | method set is shoot / liveview / settings; no power method |
| Camera's own Auto Power OFF | — | yes (self) | timer in the camera; not reachable over USB |
| Physical | no | no | no IR receiver, no Multi-Terminal, no wake-on-USB; `usbg_buspower.ko` charges the battery only |

## Why there is no "on"

A powered-off body has no USB device on the bus, no radio, and no standby rail
listening for a wake pattern. Nothing in the firmware described in
[android-api.md](android-api.md) or the module list in [firmware.md](firmware.md)
implements a wake source other than the power button. Sony-PMCA-RE defines
`powerOff()` and no counterpart — there would be nothing to send it to.

USB VBUS is not a substitute: `usbg_buspower` handles charging, and the logic
stays dead until the button is pressed.

## Why PC Remote PTP cannot do it

The advertised operation set is fixed and contains no power control:

```
0x1001-0x100a, 0x101b, 0x9201, 0x9202, 0x9205, 0x9207, 0x9209
```

The Sony control surface on this personality is `0x9207 SDIO_ControlDevice`
with the DPC input codes (`0xD2C1` half-press … `0xD2C9` FEL, `0xD2CA`
FormatMedia); it does not include a power DPC. libgphoto2's Sony block knows
exactly one remote power property, `PTP_DPC_SONY_QX_Power_Off 0xD637`, which
applies to the QX lens cameras, not ILCE bodies.

Sony's MTP extended-command operations are not served here either. Measured on
this body in PC Remote mode:

```
0x9280 -> USBError [Errno 32] Pipe error
0x9281 -> USBError [Errno 32] Pipe error
0x9282 -> USBError [Errno 32] Pipe error
```

## The MTP path (unverified on this body)

Sony's MTP stack (`libInfraMtpServer.so`) exposes an extended-command channel:

| Op | Code | Use |
|---|---|---|
| `PTP_OC_SonyDiExtCmd_write` | `0x9280` | send `{header, data}` to subsystem `param[0]` |
| `PTP_OC_SonyDiExtCmd_read` | `0x9281` | read the subsystem's reply |
| `PTP_OC_SonyReqReconnect` | `0x9282` | force a re-enumeration (e.g. to MSC) |

Payload header, little-endian, padded to `0x2000`:

```c
struct { uint32 dataSize; uint16 cmd; uint16 direction /* 0 */; uint8 pad[8]; } hdr;
/* then dataSize bytes of payload */
```

Command tuples are `(subsystem, cmd)`. `ExtBackupCommunicator` is subsystem 4:

```
(4, 1) GetSupportedCommandIds
(4, 2) NotifyBackupType      (4, 3) NotifyBackupStart   (4, 4) NotifyBackupFinish
(4, 5) ForcePowerOff         (4, 6) GetRegisterableHostNum
```

So a power-off request is `0x9280`, parameter `[4]`, data phase
`u32 len=0, u16 cmd=5, u16 dir=0, 8 zero bytes`, padded to `0x2000`, and no
read phase. This is exactly what Sony-PMCA-RE's `SonyExtCmdCamera.powerOff()`
sends after it installs an app.

Open questions that need hardware:

* does the ILCE-5000 answer `(4, 1) GetSupportedCommandIds`, and does the list
  contain 5?
* does `ForcePowerOff` turn it off, or answer `DeviceBusy` / `OperationNotSupported`?

Getting to MTP at all is the expensive part: a USB reset makes this body
re-enumerate as `054c:07c6`, and returning to PC Remote needs a replug or a
trip through *USB Connection → PC Remote* (see [protocol.md](protocol.md)).

## Turning it off without any protocol

*Menu → Setup → Power Save → Auto Power OFF* powers the body down after
inactivity. It is why long-idle USB sessions in the session archives lose the
device: the camera disappears and later re-enumerates as a charger. The timer
cannot be reprogrammed from the host — `GetDevicePropDesc` (0x1014) stalls and
`SetDevicePropValue` (0x1016) is not advertised — and the WiFi API has no
setting for it either. Set it by hand; the software side can only stay quiet.
