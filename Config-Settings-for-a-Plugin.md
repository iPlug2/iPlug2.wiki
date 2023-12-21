# Config Settings for a Plugin

config.h is where you define core settings for your plugin that need to be defined as preprocessor macros. They are then accessible to various parts of the iPlug2 build system.

## Providing values

Each setting should be defined using a C macro definition.

E.g.

`#define PLUG_NAME "IPlugEffect "`

## Basic Plugin Settings

### PLUG_NAME 

The name of the plugin as a const char string (surrounded by quotes)

e.g. "IPlugEffect"

### PLUG_MFR

The name of the plugin manufacturer as a const char string (surrounded by quotes)

e.g. "AcmeInc"

### PLUG_VERSION_HEX 0x00010000

The plugin version as a hexidecimal number with 4 hexidemical digits for the main version, and two for revision numbers

e.g. 0x00010000 or 0x00010101 (v 1.1.1)

### PLUG_VERSION_STR

The plugin version as a const char string (surrounded by quotes)

e.g. "1.0.0"

### PLUG_UNIQUE_ID 

A four character unique plugin identifier surrounded by quote marks

e.g. 'Ipef'

### PLUG_MFR_ID

A four character unique manufacturer identifier surrounded by quote marks

### PLUG_URL_STR

The URL for the plugin as a const char string (surrounded by quotes)

e.g. "https://iplug2.github.io"

### PLUG_EMAIL_STR 

The contact email address for the plugin as a const char string (surrounded by quotes)

e.g. "spam@me.com"

### PLUG_COPYRIGHT_STR 

The copyright string for the plugin as a const char string (surrounded by quotes)

e.g. "Copyright 2020 Acme Inc"

### PLUG_CLASS_NAME 

The class name for the plugin (N.B. this should not be in quotes)

e.g. 

IPlugEffect

## Bundle Settings

### BUNDLE_NAME "IPlugEffect"
### BUNDLE_MFR "AcmeInc"
### BUNDLE_DOMAIN "com"

### SHARED_RESOURCES_SUBPATH "IPlugEffect"

## Channel Settings

### PLUG_CHANNEL_IO "1-1 2-2"

## Plugin Value Settings

### PLUG_LATENCY 0

The startup latency of the plugin in samples.

### PLUG_TYPE 0

### PLUG_DOES_MIDI_IN 0

A flag indicating if the plugin supports MIDI input (1 or 0)

### PLUG_DOES_MIDI_OUT

A flag indicating if the plugin supports MIDI output (1 or 0)

### PLUG_DOES_MPE

A flag indicating if the plugin supports MIDI Polyphonic Expression (1 or 0)

### PLUG_DOES_STATE_CHUNKS

A flag indicating if the plugin saves its state in chunks (1 or 0)

### PLUG_HAS_UI

A flag indicating if the plugin has a custom UI (1 or 0)

### PLUG_WIDTH

A value indicating the default width of the plugin GUI

### PLUG_HEIGHT

A value indicating the default height of the plugin GUI

### PLUG_FPS

A value indicating the default frame rate (in frames per second) of the plugin GUI

### PLUG_SHARED_RESOURCES 0
### PLUG_HOST_RESIZE 0

## AudioUnit v2 Settings

### AUV2_ENTRY IPlugEffect_Entry
### AUV2_ENTRY_STR "IPlugEffect_Entry"
### AUV2_FACTORY IPlugEffect_Factory
### AUV2_VIEW_CLASS IPlugEffect_View
### AUV2_VIEW_CLASS_STR "IPlugEffect_View"

## AAX Settings

### AAX_TYPE_IDS 'IEF1', 'IEF2'
### AAX_TYPE_IDS_AUDIOSUITE 'IEA1', 'IEA2'
### AAX_PLUG_MFR_STR "Acme"
### AAX_PLUG_NAME_STR "IPlugEffect\nIPEF"
### AAX_PLUG_CATEGORY_STR "Effect"
### AAX_DOES_AUDIOSUITE 1

## VST3 Settings

### VST3_SUBCATEGORY "Fx"

## CLAP Settings

### CLAP_MANUAL_URL 

This setting provides the CLAP API with a URL for the plugin's manual as a const char string (surrounded by quotes)

E.g. "https://iplug2.github.io/manuals/example_manual.pdf"

### CLAP_SUPPORT_URL 

This setting provides the CLAP API with a URL for plugin support as a const char string (surrounded by quotes)

E.g. "https://github.com/iPlug2/iPlug2/wiki"

### CLAP_DESCRIPTION 

This setting provides the CLAP API with a description of the plugin as a const char string (surrounded by quotes)

E.g. "A simple audio effect for modifying gain"

### CLAP_FEATURES 

setting provides the CLAP API with a list of features. Features are a set of space-separated strings that can take any value, but it is customary to give at least the main plugin type (commonly "audio-effect" / "instrument" / "note-effect"). If this value is not defined iPlug2 will automatically provide the plugin type, but you may wish to provide other information (e.g. type of effect, information about channel configuration etc.). Common values can be found in plugin-features.h in the CLAP SDK.

E.g. "audio_effect utility" // (if not defined plugin type will be added automatically)

## APP Settings

### APP_NUM_CHANNELS 2
### APP_N_VECTOR_WAIT 0
### APP_MULT 1

A value setting the output multiplier for the application (can be used to avoid output distortion if required)

### APP_COPY_AUV3 0

### APP_SIGNAL_VECTOR_SIZE 64

A value setting the block size for processing in the app. Should be set to a power of 2 (64 is advisable)

## Resources

...