# config.h Reference

This document describes the preprocessor macros used in iPlug2 project `config.h` files.

## Plugin Identity

| Macro | Example | Description |
|-------|---------|-------------|
| `PLUG_NAME` | `"MyPlugin"` | Display name shown in hosts and menus |
| `PLUG_MFR` | `"AcmeInc"` | Manufacturer name (no spaces) |
| `PLUG_VERSION_HEX` | `0x00010000` | Version as hex: `0x00MMNNPP` (major.minor.patch) |
| `PLUG_VERSION_STR` | `"1.0.0"` | Human-readable version string |
| `PLUG_UNIQUE_ID` | `'Ipef'` | 4-character code identifying the plugin (must be unique globally) |
| `PLUG_MFR_ID` | `'Acme'` | 4-character manufacturer ID (register with Apple for AU) |
| `PLUG_URL_STR` | `"https://..."` | Plugin/company website URL |
| `PLUG_EMAIL_STR` | `"support@..."` | Support email address |
| `PLUG_COPYRIGHT_STR` | `"Copyright 2024..."` | Copyright notice |
| `PLUG_CLASS_NAME` | `MyPlugin` | C++ class name (unquoted, no spaces) |

## Bundle Configuration

Used for macOS/iOS bundle identifiers (e.g., `com.AcmeInc.MyPlugin`).

| Macro | Example | Description |
|-------|---------|-------------|
| `BUNDLE_NAME` | `"MyPlugin"` | Bundle name component |
| `BUNDLE_MFR` | `"AcmeInc"` | Manufacturer component |
| `BUNDLE_DOMAIN` | `"com"` | Domain component (typically `"com"`) |
| `SHARED_RESOURCES_SUBPATH` | `"MyPlugin"` | Subfolder name for shared resources |

## Audio I/O Configuration

| Macro | Example | Description |
|-------|---------|-------------|
| `PLUG_CHANNEL_IO` | `"2-2"` | Channel configuration string (see below) |
| `PLUG_LATENCY` | `0` | Plugin latency in samples (0 for no latency) |

### Channel I/O Format

The `PLUG_CHANNEL_IO` string defines supported input-output configurations:

| Format | Meaning |
|--------|---------|
| `"2-2"` | Stereo in, stereo out |
| `"1-1 2-2"` | Mono or stereo (space-separated alternatives) |
| `"0-2"` | No input, stereo out (instrument/synth) |
| `"0-0"` | No audio I/O (MIDI effect) |
| `"6-6 8-8"` | Surround formats (5.1, 7.1) |
| `"2.1-2"` | Stereo + 1 sidechain in, stereo out |
| `"1.2-1"` | Mono + 2 sidechain in, mono out |

Sidechain notation: `main.sidechain-output`

## Plugin Type & Capabilities

| Macro | Values | Description |
|-------|--------|-------------|
| `PLUG_TYPE` | `0` | Effect (processes audio) |
| | `1` | Instrument/Synth (generates audio from MIDI) |
| | `2` | MIDI Effect (processes MIDI only) |
| `PLUG_DOES_MIDI_IN` | `0`/`1` | Plugin receives MIDI input |
| `PLUG_DOES_MIDI_OUT` | `0`/`1` | Plugin sends MIDI output |
| `PLUG_DOES_MPE` | `0`/`1` | Plugin supports MIDI Polyphonic Expression |
| `PLUG_DOES_STATE_CHUNKS` | `0`/`1` | Use custom serialization (override `SerializeState`/`UnserializeState`) |

## UI Configuration

| Macro | Example | Description |
|-------|---------|-------------|
| `PLUG_HAS_UI` | `1` | Plugin has a graphical UI (`0` for no UI) |
| `PLUG_WIDTH` | `600` | Default UI width in pixels |
| `PLUG_HEIGHT` | `400` | Default UI height in pixels |
| `PLUG_FPS` | `60` | UI refresh rate (frames per second) |
| `PLUG_SHARED_RESOURCES` | `0` | Use shared resources folder (`1` to enable) |
| `PLUG_HOST_RESIZE` | `0` | Allow host/user to resize UI (`1` to enable) |

### Resizable UI (when `PLUG_HOST_RESIZE` = 1)

| Macro | Example | Description |
|-------|---------|-------------|
| `PLUG_MIN_WIDTH` | `256` | Minimum allowed width |
| `PLUG_MIN_HEIGHT` | `256` | Minimum allowed height |
| `PLUG_MAX_WIDTH` | `8192` | Maximum allowed width |
| `PLUG_MAX_HEIGHT` | `8192` | Maximum allowed height |

## AUv2 (Audio Unit) Configuration

Required for macOS Audio Unit builds.

| Macro | Example | Description |
|-------|---------|-------------|
| `AUV2_ENTRY` | `MyPlugin_Entry` | Entry point function name (unquoted) |
| `AUV2_ENTRY_STR` | `"MyPlugin_Entry"` | Entry point as string |
| `AUV2_FACTORY` | `MyPlugin_Factory` | Factory function name |
| `AUV2_VIEW_CLASS` | `MyPlugin_View` | View class name |
| `AUV2_VIEW_CLASS_STR` | `"MyPlugin_View"` | View class as string |

These should follow the pattern `[PLUG_CLASS_NAME]_Entry`, `[PLUG_CLASS_NAME]_Factory`, `[PLUG_CLASS_NAME]_View`.

## AAX (Pro Tools) Configuration

Required for Avid Pro Tools AAX builds.

| Macro | Example | Description |
|-------|---------|-------------|
| `AAX_TYPE_IDS` | `'EFX1', 'EFX2'` | Type ID(s) for real-time processing (one per channel config) |
| `AAX_TYPE_IDS_AUDIOSUITE` | `'EFA1', 'EFA2'` | Type ID(s) for AudioSuite (offline) processing |
| `AAX_PLUG_MFR_STR` | `"Acme"` | Manufacturer name for AAX |
| `AAX_PLUG_NAME_STR` | `"MyPlugin\nMPLG"` | Display name + short name (newline-separated) |
| `AAX_PLUG_CATEGORY_STR` | `"Effect"` | Category: `"Effect"`, `"Synth"`, `"SoundField"`, etc. |
| `AAX_DOES_AUDIOSUITE` | `1` | Support offline AudioSuite processing (`0`/`1`) |

## VST3 Configuration

| Macro | Example | Description |
|-------|---------|-------------|
| `VST3_SUBCATEGORY` | `"Fx"` | VST3 category string |

Common VST3 subcategories:
- Effects: `"Fx"`, `"Fx|Delay"`, `"Fx|Reverb"`, `"Fx|EQ"`, `"Fx|Dynamics"`, `"Fx|Spatial"`
- Instruments: `"Instrument|Synth"`, `"Instrument|Sampler"`

## CLAP Configuration

| Macro | Example | Description |
|-------|---------|-------------|
| `CLAP_MANUAL_URL` | `"https://..."` | URL to plugin manual |
| `CLAP_SUPPORT_URL` | `"https://..."` | URL for support/issues |
| `CLAP_DESCRIPTION` | `"A gain plugin"` | Short plugin description |
| `CLAP_FEATURES` | `"audio-effect"` | Feature tags (comma-separated in quotes) |

Common CLAP features:
- `"audio-effect"`, `"instrument"`, `"note-effect"`
- `"analyzer"`, `"synthesizer"`, `"sampler"`
- `"distortion"`, `"filter"`, `"equalizer"`, `"compressor"`, `"limiter"`
- `"reverb"`, `"delay"`, `"chorus"`, `"flanger"`, `"phaser"`

## Standalone App Configuration

| Macro | Example | Description |
|-------|---------|-------------|
| `APP_NUM_CHANNELS` | `2` | Number of audio output channels |
| `APP_N_VECTOR_WAIT` | `0` | Number of buffer cycles to wait before processing |
| `APP_MULT` | `1` | UI scale multiplier (e.g., `0.25` for quarter size) |
| `APP_COPY_AUV3` | `0` | Copy AUv3 extension into app bundle (`1` to enable) |
| `APP_SIGNAL_VECTOR_SIZE` | `64` | Default audio buffer size in samples |

## Resource Definitions

Define constants for resource filenames (fonts, images, etc.):

```c
// Fonts
#define ROBOTO_FN "Roboto-Regular.ttf"
#define FORK_AWESOME_FN "forkawesome-webfont.ttf"

// Images (with @2x variants for Retina)
#define PNGKNOB_FN "knob.png"
#define PNGKNOB_2X_FN "knob@2x.png"

// SVG graphics
#define SVGKNOB_FN "knob.svg"
```

Convention: Use `_FN` suffix for filename macros. Reference these in code to avoid hardcoded strings.

## Example Configurations

### Effect Plugin
```c
#define PLUG_TYPE 0
#define PLUG_CHANNEL_IO "1-1 2-2"
#define PLUG_DOES_MIDI_IN 0
#define VST3_SUBCATEGORY "Fx"
#define AAX_PLUG_CATEGORY_STR "Effect"
#define CLAP_FEATURES "audio-effect"
```

### Instrument Plugin
```c
#define PLUG_TYPE 1
#define PLUG_CHANNEL_IO "0-2"
#define PLUG_DOES_MIDI_IN 1
#define PLUG_DOES_MPE 1
#define VST3_SUBCATEGORY "Instrument|Synth"
#define AAX_PLUG_CATEGORY_STR "Synth"
#define CLAP_FEATURES "instrument"
```

### MIDI Effect Plugin
```c
#define PLUG_TYPE 2
#define PLUG_CHANNEL_IO "0-0"
#define PLUG_DOES_MIDI_IN 1
#define PLUG_DOES_MIDI_OUT 1
#define VST3_SUBCATEGORY "Instrument|Synth"  // VST3 limitation
```

### Sidechain Effect
```c
#define PLUG_CHANNEL_IO "2-2 2.1-2 2.2-2"  // Stereo with optional sidechain
```

### Surround Plugin
```c
#define PLUG_CHANNEL_IO "2-2 6-6 8-8"  // Stereo, 5.1, 7.1
#define VST3_SUBCATEGORY "Fx|Spatial"
#define AAX_PLUG_CATEGORY_STR "SoundField"
```

### Resizable UI
```c
#define PLUG_HOST_RESIZE 1
#define PLUG_MIN_WIDTH 256
#define PLUG_MIN_HEIGHT 256
#define PLUG_MAX_WIDTH 8192
#define PLUG_MAX_HEIGHT 8192
```
