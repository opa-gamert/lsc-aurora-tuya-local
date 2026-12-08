# LSC Aurora floor lamp — local control with `tuya-local`

A device profile for Home Assistant that drives the **LSC Smart Connect Aurora
floor lamp** locally, without the Tuya cloud: aurora scenes, ambient animations,
animation speed, white light, colour, the music-mode setting and a countdown
timer.

| | |
|---|---|
| Product ID | `yivl1cgcemaj5czl` |
| Tuya category | `dd` |
| Tuya protocol | 3.5 (TCP port 6668) |
| Tested with | Home Assistant 2026.11.3, `tuya-local` 2026.11.2, `tinytuya` 1.21.2 |

You still need the **local key of your own lamp** (read it from the Tuya cloud
once, for example with `python -m tinytuya wizard`). No keys, device IDs or IP
addresses are in this repository.

## What works locally

- On/off and master brightness (DP 20 / 22)
- Layer choice: Aurora, Ambient or White, freely combinable (DP 101 / 102 / 103).
  Each layer is exposed as its own `light` entity with dedicated controls:
  - **White light**: On/off (DP 103), brightness (DP 22) and colour temperature (DP 23, 2700–6500 K).
  - **Ambient light**: On/off (DP 102), colour wheel (DP 24), ambient animation modes 1–6 (DP 107) directly as light effects, and the colour/animation switch (DP 106) as a `select`.
  - **Aurora light**: On/off (DP 101), colour brightness (DP 110) and aurora scenes 1–8 (DP 104) directly as light effects.
- Ambient animation speed 1–100 (DP 108)
- Countdown timer (DP 26 in seconds, DP 109 in minutes, both exposed: a `number`
  to set it and a diagnostic `sensor` that shows the time left)
- The music-mode setting (DP 105) is **write-only**: a write reaches the lamp and
  the app, but the mode itself cannot be selected from Home Assistant yet. See
  [Music mode](#music-mode-dp-105--write-only-and-not-yet-usable).

## What does not work locally

DP 21, 25, 27, 28, 29, 30 and 111 read `null`, accept no useful value and change
nothing when written. DP 21 (`color_mode`) is only exposed as a mode marker on
the Ambient and White light entities, never as a value to set directly.

The obvious suspect for music, DP 110, turned out to be **colour brightness**,
not music: it writes the `v` component of DP 24. So it is exposed as part of the
light, not as a music entity.

## Music mode (DP 105) — write-only and not yet usable

Earlier versions of this profile said music was cloud-only. That is only half
true. DP 105 never appears in a local status response (`updatedps` returns
nothing either), so nothing can be read back, but **a write to it does arrive**:
the app changes immediately, including the per-mode sensitivity sliders.
What does not work yet is selecting a mode — every payload tried so far ends up
as Rock at 0 % sensitivity.

What was measured on 8 December 2026:

- A local monitor sees only DP `20, 22, 23, 24, 26, 101, 102, 103, 104, 109`.
  DP 105 is never reported, so a `select` bound to it reads `unknown` after every
  change. The lamp does not echo the value.
- **The app decodes DP 105 as Base64.** It is not hex and not plain text. A test
  that wrote 31-byte hex strings such as `010100036432…` was decoded by the app
  *as Base64*: the six sensitivity values the app then displayed (53, 94, 77,
  55, 100, 100) are exactly bytes 1, 2, 4, 5, 7 and 8 of the Base64 decoding of
  that ASCII string, with anything above 100 clamped to 100. So the payload on
  the wire has to be Base64 of the binary structure, and the binary structure is
  what the app parses.
- Copying the six Base64 presets from another Tuya profile
  (`hdmi_ambient65_light.yaml`, its DP 52 "music style") does not select a mode
  here: every option lands on Rock with 0 % sensitivity.
- The payload carries **per-mode sensitivity bytes**, several in one value, not a
  single global sensitivity. Which offset belongs to which mode, and which byte
  selects the active mode, is not known yet.
- Tuya's published local-music layout (`MicMusicFormatter`: version, power, id,
  option nibble, speed, sensitivity, three bytes, brightness, then 3-byte
  hue/saturation units) does not fit these measurements one-to-one.

The `Muziekmodus` select is in the profile as an experiment; treat its six
options as placeholders. The authoritative bytes will have to come from capturing
what the official app itself writes to DP 105.

## Installation

1. Install [`tuya-local`](https://github.com/make-all/tuya-local) through HACS
   (or manually) and restart Home Assistant once.
2. Copy `aurora_lsc.yaml` into `config/custom_components/tuya_local/devices/`.
3. Restart Home Assistant so the profile is picked up.
4. **Settings → Devices & Services → Add Integration → Tuya Local.** The lamp is
   recognised by its product ID, or pick *LSC Smart Connect Aurora floor lamp*
   from the list when asked for the device type.
5. Enter the lamp's IP address, device ID and local key, and choose protocol
   version **3.5**.

Give the device a name you like; entity IDs are derived from it, for example
`light.aurora_floor_lamp`, `light.aurora_floor_lamp_aurora`,
`light.aurora_floor_lamp_ambient`, `light.aurora_floor_lamp_wit` and
`number.aurora_floor_lamp_timer`. The friendly names in the profile are English;
rename them freely.

## Entities

| Entity | DP | Notes |
|---|---|---|
| `light` (Main) | 20, 22 | main light: on/off, master brightness |
| `light` Aurora | 101, 110, 104 | aurora layer: on/off, colour brightness, scenes 1–8 as effects |
| `light` Ambient | 102, 21, 24, 107 | ambient layer: on/off, colour wheel (HS), ambient modes 1–6 as effects |
| `light` White | 103, 21, 22, 23 | white layer: on/off, brightness, colour temperature (2700–6500 K) |
| `select` Ambient mode | 106 | `colour` or `mode`, i.e. static colour or animation |
| `select` Music mode | 105 | experimental, write-only; does not select a mode yet |
| `number` Ambient speed | 108 | animation speed, 1–100 |
| `number` Timer | 26 | countdown in seconds, 0–86400 |
| `sensor` Timer remaining | 109 | diagnostic, minutes left |

The layers can be on at the same time; the lamp mixes them.

## Data points

| DP | Type | Meaning | Values |
|---|---|---|---|
| 20 | boolean | power | the only real on/off |
| 21 | string | `color_mode` | `white` or `colour`; sets operating mode |
| 22 | integer | white / layer brightness | 10–1000 |
| 23 | integer | white colour temperature | 0–1000, mapped to 2700–6500 K |
| 24 | hex | colour | `hhhhssssvvvv`: h 0–360, s 0–1000, v 0–1000 |
| 25 | — | — | `null` |
| 26 | integer | countdown | seconds; the lamp resets it to 0 when it fires |
| 27, 28, 29, 30 | — | — | `null` |
| 101 | boolean | aurora layer | app tab 1 |
| 102 | boolean | ambient layer | app tab 2 |
| 103 | boolean | white layer | app tab 3 |
| 104 | string | aurora scene | `"1"`–`"8"` |
| 105 | string | music data | Base64 of a binary music record; write-only, never reported locally |
| 106 | string | ambient mode | `colour` or `mode` |
| 107 | string | ambient mode | `"1"`–`"6"` |
| 108 | integer | ambient speed | 1–100 |
| 109 | integer | countdown | minutes; the same countdown as DP 26 |
| 110 | integer | colour brightness | 0–1000; writes the `v` of DP 24 |
| 111 | — | — | `null` |

## Scenes and ambient modes

Aurora scenes (DP 104):

| Value | Scene |
|---|---|
| `1` | red |
| `2` | green |
| `3` | blue |
| `4` | red / green |
| `5` | red / blue |
| `6` | green / blue |
| `7` | RGB (1), red base |
| `8` | RGB (2), orange base |

Ambient modes (DP 107):

| Value | Mode |
|---|---|
| `1` | Ice land blue |
| `2` | Sea of clouds |
| `3` | Firefly night |
| `4` | Grassland |
| `5` | Late autumn |
| `6` | Party |

## Behaviour worth knowing

- **A scene overrides DP 24.** While an aurora scene is active, writing a colour
  has no visible effect; selecting a scene makes the lamp set DP 24 itself. DP 24
  is the colour of the static ambient layer.
- **DP 110 ignores an identical value.** Writing the same brightness twice does
  nothing the second time.
- **DP 110 wants a plain integer.** Writing JSON such as `{"v":500}` sets `v` to
  0, and `true` becomes `1`. Only a number behaves as expected.
- **`v` = 0 or 1 still glows faintly.** The lamp emits a weak light at the bottom
  of the range; fully off is only DP 20.
- **The timer keeps running on the lamp.** On expiry the lamp sets DP 20 to
  `false` and both countdown DPs to 0, so the light entity turns off by itself.
- **After a power cycle some DPs stay silent** (107, 108, 110) until they are
  written, so the matching entities briefly show *unknown*.
- **Aurora and Ambient animations are generated by the lamp.** Only the scene,
  mode and speed are sent; no per-frame data flows from Home Assistant.
- **A write-only DP reads back as unknown.** DP 105 is never part of a status
  response, so a `select` on it cannot show its own state.

## How this was worked out

The device was added through `tuya-local` with a hand-written profile. The data
points were mapped by reading the live device with `tinytuya`, writing one DP at
a time and watching the lamp and the remaining DPs, and by monitoring all DPs
while operating the official app. Values that read `null` in every state, and
that change nothing when written, are not exposed.

Music mode was narrowed down separately: writes to DP 105 were compared with what
the app displayed, a local status monitor and `updatedps` were used to confirm the
DP is write-only, and a deliberate hex-versus-Base64 experiment showed that the
app Base64-decodes the value and reads a per-mode structure out of it.

## License

MIT — see [LICENSE](LICENSE). The profile format belongs to the
[`tuya-local`](https://github.com/make-all/tuya-local) project; this repository
is an independent copy for one device and is not affiliated with LSC or Tuya.
