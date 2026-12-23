# Creative & Hardware Workbenches

> Production applications built on ShadowClaw's modular ESM runtime, TC39 Signals, Web Components, OPFS storage, and declarative WebMCP tools.

---

## [ShadowClaw DAW](https://xt-ml.github.io/shadow-claw-daw/)

- **Repo**: <https://github.com/xt-ml/shadow-claw-daw>
- **LLM Context**: <https://xt-ml.github.io/shadow-claw-daw/llms.txt>
- **Agent Guide**: <https://xt-ml.github.io/shadow-claw-daw/AGENTS.md>

Zero-runtime-dependency in-browser Digital Audio Workstation (DAW) built with Vanilla JS Web Audio API, Web MIDI API, TC39 Signals, and strict TypeScript 7 JSDoc type checking (`tsc --noEmit` over single-export kebab-case `.js` modules).

- **Audio Editing, Spectral DSP & WSOLA**: Non-destructive clip editing (`split`, `trim`, `duplicate`, `join`, equal-power `crossfade`, gain envelopes, `split_at_silences`), offline `Float32Array` DSP with lossless undo (`normalize`, EBU R128 LUFS/RMS `loudness`, `click_removal`, tone/noise/DTMF generators), radix-2 FFT/STFT spectral restoration (`noise_profile` + `noise_reduction`, `spectral_edit`, spectrogram palettes), WSOLA time-stretching/pitch-shifting, and point/region/spectral label tracks.
- **Synthesis, Composition & Shared Audio**: SoundFont 2 engine (`A320U.sf2`, `gm-lofi.sf2`, 128 GM instruments + procedural drums), multi-bar `SongSpec` arrangement engine, and shared ShadowClaw `AudioHost` routing (`daw` output bus + optional live `vm` bus capture).
- **Web MIDI & Keyboard**: Hardware MIDI I/O with MIDI Learn CC mapping, Soft Takeover, `M-VAVE SMC-Mixer` bank preset, plus an accessible on-screen/QWERTY `<shadow-claw-daw-midi-keyboard>`.
- **UI, Tools & Skills**: **15** `<shadow-claw-daw-*>` Custom Elements (mobile-first CSS Container Queries, full-width focus views), **50** declarative `scdaw_*` WebMCP tools, **15** autonomous skills (`/song`, `/beat`, `/jam`, `/acid-jam`, `/trap-beat`, `/lofi-session`, `/soundfont-orchestra`, `/mixdown`, `/bounce`, `/scdaw-status`, `/scdaw-doctor`, `/scdaw-automate`, `/scdaw-audio-clip`, `/audio-editing`, `/scdaw-record`), 16/24/32-bit offline WAV bounce, stem ZIP export, `.mid` & `.dawproject` v1.0 interchange, and `#file=`/`?file=` URL sharing (`?autoplay=true`).

**Published Pages**: [Live Workbench](https://xt-ml.github.io/shadow-claw-daw/main/) · [Architecture](https://xt-ml.github.io/shadow-claw-daw/main/architecture/) · [50 WebMCP Tools](https://xt-ml.github.io/shadow-claw-daw/main/tools/) · [Skills](https://xt-ml.github.io/shadow-claw-daw/main/skills/) · [Workbench UI](https://xt-ml.github.io/shadow-claw-daw/main/workbench/) · [Attribution](https://xt-ml.github.io/shadow-claw-daw/main/porting-and-attribution/) · [Troubleshooting](https://xt-ml.github.io/shadow-claw-daw/main/troubleshooting/) · [Examples](https://xt-ml.github.io/shadow-claw-daw/main/examples/) · [Memory](https://xt-ml.github.io/shadow-claw-daw/main/memory/)

---

## [ShadowClaw Draw](https://xt-ml.github.io/shadow-claw-draw/)

- **Repo**: <https://github.com/xt-ml/shadow-claw-draw>
- **LLM Context**: <https://xt-ml.github.io/shadow-claw-draw/llms.txt>
- **Agent Guide**: <https://xt-ml.github.io/shadow-claw-draw/AGENTS.md>

Three-studio, mobile-first graphical suite built with Vanilla ESM JavaScript (strict TypeScript 7 JSDoc checking), TC39 Signals, OPFS workspace storage, and Cross-Studio Bridge (`globalThis.__scdraw`):

1. **Vector Studio (`/main/`)**: Inkscape-inspired live SVG DOM editor with 13 tools (`Select`, `Node`, `Pen`, `Pencil`, `Rect`, `Ellipse`, `Polygon`, `Star`, `Line`, `Text`, `Picker`, `Pan`, `Zoom`), Bezier node/handle editing, RDP smoothing, align/distribute, grouping, layers, and live SVG XML inspector.
2. **Bitmap Studio (`/main/bitmap/`)**: GIMP-inspired multi-layer pixel canvas with 8 tools, 8 blend modes, document-space offset layers (non-destructive `Move` up to `4096×4096`), rectangular/inverted selection masking + Cut/Copy/Paste clipboard, crop/flip/rotate, and a 10-group real-time Canvas filter pipeline.
3. **Animation Studio (`/main/animation/`)**: Vector & Bitmap frame/keyframe studio with onion skinning, Inkscape cubic Bezier path-morph & arc-length trajectory tweening, GIMP CIE L\*a\*b\* box-cut quantization + dithering + delta-frame GIF89a, pure-JS APNG & SMIL/CSS Animated SVG, GIFWorks screen/webcam capture + dual-handle `[In … Out]` trim, PNG Sprite Sheet + JSON atlas, WebM, and optional lazy CDN WASM accelerators (`gifski-wasm`, `gifsicle-wasm-browser`, `@ffmpeg/ffmpeg` for MP4).

**Components & Tools**: **15** `<shadow-claw-draw-*>` Web Components and **36** declarative `scdraw_*` WebMCP tools, with `@container` phone ergonomics and Full Screen mode.

**Published Pages**: [Vector Studio](https://xt-ml.github.io/shadow-claw-draw/main/) · [Bitmap Studio](https://xt-ml.github.io/shadow-claw-draw/main/bitmap/) · [Animation Studio](https://xt-ml.github.io/shadow-claw-draw/main/animation/) · [Architecture & Tools](https://xt-ml.github.io/shadow-claw-draw/main/architecture/) · [Vector Tools](https://xt-ml.github.io/shadow-claw-draw/main/vector-studio-tools/) · [Bitmap Tools](https://xt-ml.github.io/shadow-claw-draw/main/bitmap-studio-tools/) · [Animation Tools](https://xt-ml.github.io/shadow-claw-draw/main/animation-studio-tools/) · [Attribution](https://xt-ml.github.io/shadow-claw-draw/main/porting-and-attribution/) · [Memory](https://xt-ml.github.io/shadow-claw-draw/main/memory/)

---

## [TinyDuino LightMeter](https://xt-ml.github.io/shadow-claw-light-meter/)

- **Repo**: <https://github.com/xt-ml/shadow-claw-light-meter>
- **LLM Context**: <https://xt-ml.github.io/shadow-claw-light-meter/llms.txt>
- **Agent Guide**: <https://xt-ml.github.io/shadow-claw-light-meter/AGENTS.md>
- **Wokwi Simulation**: <https://wokwi.com/projects/479603659463545857>

Hardware sensory workbench and telemetry engine for a 4-layer TinyDuino stack (`ASM2001` ATmega328P + `ASD2112` Bluegiga BLE112 + `ASD2101` USB + `ASD2009` Proto board + KY-018 photoresistor on Pin A0):

- **Transport & Simulation**: Web Bluetooth GATT / Silicon Labs BGAPI (Handle 17 write, Handle 20 notify, 300ms BlueZ CCCD settling delay), 250ms/500ms/1000ms telemetry streaming, Pin 13 & Pin 7 LED controls, packet inspector, offline virtual simulator, and Wokwi C-chip BLE112 emulation.
- **UI, Tools & Skills**: `<shadow-claw-light-meter-control-panel>` (dual SVG dials + 60-sample waveform canvas), **13** declarative `tinyduino_*` WebMCP sensory tools (`tinyduino_read_light`, `tinyduino_ambient_level`, `tinyduino_set_led`, etc.), and **6** autonomous skills (`/lightmeter`, `/nightlight`, `/tinyduino-status`, `/tinyduino-doctor`, `/daylight-harvest`, `/dusk-trigger`).

**Published Pages**: [Portal Index](https://xt-ml.github.io/shadow-claw-light-meter/main/) · [Interactive Workbench](https://xt-ml.github.io/shadow-claw-light-meter/main/tinyduino/) · [Hardware Architecture](https://xt-ml.github.io/shadow-claw-light-meter/main/hardware-architecture/) · [Wiring](https://xt-ml.github.io/shadow-claw-light-meter/main/wiring-schematic/) · [BLE112 BGAPI](https://xt-ml.github.io/shadow-claw-light-meter/main/ble112-bgapi/) · [KY-018 Calibration](https://xt-ml.github.io/shadow-claw-light-meter/main/ky018-calibration/) · [Field Diagnostics](https://xt-ml.github.io/shadow-claw-light-meter/main/field-diagnostics/) · [Divider Math](https://xt-ml.github.io/shadow-claw-light-meter/main/divider-math/) · [Wokwi Simulation](https://xt-ml.github.io/shadow-claw-light-meter/main/wokwi-simulation/) · [Firmware Guide](https://xt-ml.github.io/shadow-claw-light-meter/main/firmware-guide/) · [WebMCP Tools](https://xt-ml.github.io/shadow-claw-light-meter/main/webmcp-tools/) · [Agent Skills](https://xt-ml.github.io/shadow-claw-light-meter/main/agent-skills/) · [Workbench UI](https://xt-ml.github.io/shadow-claw-light-meter/main/workbench-ui/) · [Namespace Isolation](https://xt-ml.github.io/shadow-claw-light-meter/main/namespace-isolation/) · [Troubleshooting](https://xt-ml.github.io/shadow-claw-light-meter/main/troubleshooting/) · [Download Center](https://xt-ml.github.io/shadow-claw-light-meter/main/download-center/) · [Memory](https://xt-ml.github.io/shadow-claw-light-meter/main/memory/)

---

## [ShadowClaw RTL-SDR](https://xt-ml.github.io/shadow-claw-rtl-sdr/)

- **Repo**: <https://github.com/xt-ml/shadow-claw-rtl-sdr>
- **LLM Context**: <https://xt-ml.github.io/shadow-claw-rtl-sdr/llms.txt>
- **Agent Guide**: <https://xt-ml.github.io/shadow-claw-rtl-sdr/AGENTS.md>

Mobile-first, in-browser software-defined radio (SDR) workbench built with plain JavaScript, JSDoc, and Web Components, pairing `@jtarrio/webrtlsdr` (WebUSB RTL2832U reception) and `@jtarrio/signals` (live demodulation) with a shared `CompositeReceiver` pipeline and MIT license.

- **Reception, Demodulation & Zero-Hardware Demo**: User-activated WebUSB RTL2832U reception on Chromium (HTTPS or `localhost`) with WBFM, NBFM, AM, USB, LSB, and CW demodulation, canonical mode presets, hardware-gated bias tee, passive USB disconnect handling, graceful `AudioContext` degradation with mute, and a built-in deterministic **Synthetic RF Demo** source (`100.0`, `100.45`, `121.5`, `146.52`, `162.55 MHz`) that runs on any modern browser without hardware.
- **Spectrum, Waterfall & Scope**: Configurable `512–8192` FFT spectrum with worker fallback, dB floor/ceiling gradient bar, `neutral`/`cubehelix`/`warm`/`cool` palettes, synchronized zoom/pan slicing with touch pan slider, draggable VFO passband center & bandwidth handles, JSON export, frequency-shifted 64-frame single-`ImageData` waterfall, and a decimated 2048-point I/Q oscilloscope (waveform, constellation, I, Q) with visibility/hidden lifecycle cleanup.
- **Multi-VFOs, SigMF Capture/Replay & Bookmarks**: Immutable multi-VFO state (snap steps, offsets, duplicate guard, out-of-band badges); `CaptureController` SigMF `ci8`/`ci16_le`/`cf32_le` recording with buffer copy isolation, bounded queue backpressure, File System Access API streaming (with Blob fallback), and abort on retune/stop/disconnect; paced replay with seek, pause/resume, and `0.5×`–`2×` speed; plus bookmark search, sample band presets, and dialog-confirmed JSON import/export.
- **Agentic SDR & UI**: **14** `<shadow-claw-rtl-sdr-*>` Web Components (plus compatibility `<shadow-claw-rtl-sdr-control-panel>`), **14** annotated `rtl_sdr_*` WebMCP tools (`rtl_sdr_connect` remains gesture-safe), **5** declarative skills (`/rtl-sdr`, `/rtl-sdr-band-scan`, `/rtl-sdr-identify`, `/rtl-sdr-capture`, `/rtl-sdr-demo-tour`), `BroadcastChannel("shadow-claw-rtl-sdr")` RPC bridge, resizable persisted desktop dock splitter (`280–560px`), focus views, scoped reset dialogs, and an operator **Agent Control strip** with **Undo** and persisted **Agent: Read-only** lock.

**Published Pages**: [Portal Index](https://xt-ml.github.io/shadow-claw-rtl-sdr/main/) · [RTL-SDR WebUSB Workbench](https://xt-ml.github.io/shadow-claw-rtl-sdr/main/rtl-sdr/) · [Architecture & Signal Pipeline](https://xt-ml.github.io/shadow-claw-rtl-sdr/main/architecture/) · [Workbench Guide](https://xt-ml.github.io/shadow-claw-rtl-sdr/main/workbench/) · [Recording & Replay](https://xt-ml.github.io/shadow-claw-rtl-sdr/main/recording-replay/) · [Troubleshooting](https://xt-ml.github.io/shadow-claw-rtl-sdr/main/troubleshooting/) · [Attribution & Provenance](https://xt-ml.github.io/shadow-claw-rtl-sdr/main/attribution/)
