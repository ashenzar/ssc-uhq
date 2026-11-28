# SSC UHQ on Linux: match Samsung's encoder driving logic

<details open>
<summary><strong>Disclaimer</strong></summary>

> **Disclaimer.** This project does NOT include or distribute Samsung's proprietary
> `libScalable_Encoder.so` codec. You must extract it yourself from official Samsung
> firmware for a device you own. See [Obtaining the encoder](#obtaining-the-encoder) below.
> The author did all the reverse engineering documented here for personal interoperability
> on their own devices, under DMCA §1201(f) and EU Directive 2009/24 Art 6.

</details>

<details open>
<summary><strong>Goal</strong></summary>

Make SSC UHQ (24-bit, 96 kHz) on the Galaxy Buds3 Pro sound correct from Linux. The method
is to learn from Samsung's own Bluetooth stack how a phone drives `libScalable_Encoder.so`
and packetizes SSC, then reproduce that behaviour in our openssc-based PipeWire plugin.

Phase 4 then rebuilt the encoder itself. `codec/` is libopus
v1.1 plus a patch series that reproduces `libScalable_Encoder.so` byte for byte. The plugin
runs it natively instead of running the blob under qemu.

Phase 5 brought UHQ to a phone that doesn't support it. On a Galaxy A51, a patched Bluetooth
stack and the S24U encoder stream UHQ-584 to the buds. See [Galaxy A51](#galaxy-a51-phase-5).

</details>

<details open>
<summary><strong>Current state (2026-10-27)</strong></summary>

- The plugin uses the native encoder rebuild (`SSCENC_BACKEND=native`, `codec/`). It is bit-exact with Samsung's blob and needs no qemu (F46, F47). The blob under qemu is the fallback (`SSCENC_BACKEND=blob`).
- The default profile is UHQ-584 (584 kbps, 96 kHz codec, bits=34).
- SPA resample quality is 10 (160 taps, cutoff 0.958, PipeWire 1.6.8's default exp window). Quality 14 (1024 taps) sounded no different (D39).
- Every profile (uhq-584, uhq-291, uhq-152, basic-229) sounds clean at shift 0 with 44.1k to 96k sources, with Wi-Fi on or off (F41). The old ranking of profiles came from listening with the encoder input too hot (F38.7, F40), so it is withdrawn.

<details>
<summary><strong>Graph modes</strong></summary>

`ssc-switch status` shows `[profile mode]`, for example `[uhq direct]`.

| Mode | Graph rate | 44.1k source | 48k source | 88.2k source | 96k source |
|------|-----------|-------------|-----------|-------------|-----------|
| direct | 96k locked | SPA 44.1→96k (2.177:1) | SPA 48→96k (2:1) | SPA 88.2→96k (1.088:1) | passthrough |
| normal | 48k locked | SPA 44.1→48k (1.088:1) + BT-sink 48→96k (2:1) | passthrough + BT-sink 48→96k (2:1) | 88.2→48k (downmix!) + 48→96k | 96→48k (downmix!) + 48→96k |
| hires | 48k+96k | SPA 44.1→48k + BT-sink 48→96k | passthrough + BT-sink 48→96k | SPA 88.2→96k (1.088:1) | passthrough |

- **direct.** One SPA resample step to 96k. Use it for mixed-rate sources. A 44.1k source
  gets the hard 2.177:1 ratio, and quality 10 handles it as well as 14 did to the ear (D39).
- **normal.** A 44.1k source gets two resamples, each with a clean ratio. Use it if you only
  listen to 44.1k. It destroys 88.2k and 96k content by downsampling to 48k and back up.
- **hires.** PipeWire picks the closest allowed rate, so every source gets a clean ratio.
  This is the best default, and ssc-auto switches to it when it detects a hi-res stream.

</details>

<details>
<summary><strong>Hardware</strong></summary>

- ThinkPad (Intel AX201), Manjaro, PipeWire 1.6.8 with a patched bluez5 plugin
  (HFP mic fix) and the openssc SSC codec plugin
- Galaxy Buds3 Pro, capability byte 0x3e
- Encoder: the native x86_64 helper since 2026-10-26, built with tables extracted from the S24U blob. The fallback is Samsung's S24U `libScalable_Encoder.so` under qemu-aarch64 and systemd-run.

</details>

<details>
<summary><strong>Config files</strong></summary>

| File | Purpose |
|------|---------|
| `~/.config/systemd/user/wireplumber.service.d/sscenc.conf` | SSC codec env vars (profile, bits, encoder blob, RTP timestamps) |
| `~/.config/systemd/user/wireplumber.service.d/spa-bluez5-fix.conf` | HFP mic fix (patched libspa-bluez5.so path) |
| `~/.config/pipewire/pipewire.conf.d/50-ssc-uhq-rate.conf` | Graph allowed rates (default: 48k locked) |
| `~/.config/pipewire/pipewire.conf.d/51-resample-quality.conf` | SPA resample quality (10) |
| `~/.config/pipewire/pipewire-pulse.conf.d/51-resample-quality.conf` | SPA resample quality for PulseAudio clients (10) |
| `~/.config/pipewire/client.conf.d/51-resample-quality.conf` | SPA resample quality for native PW clients (10) |
| `~/.config/wireplumber/wireplumber.conf.d/52-buds-default-a2dp-ssc.conf` | Default to SSC when the buds reconnect |
| `~/.config/systemd/user/ssc-auto.service` | systemd user service for ssc-auto (disabled by default) |

`config/` holds a backup of every config, laid out to mirror the install paths. To restore
them after a PipeWire or WirePlumber update:

```sh
cp config/systemd-user/wireplumber.service.d/* ~/.config/systemd/user/wireplumber.service.d/
cp config/systemd-user/ssc-auto.service        ~/.config/systemd/user/
cp config/pipewire.conf.d/*                    ~/.config/pipewire/pipewire.conf.d/
cp config/pipewire-pulse.conf.d/*              ~/.config/pipewire/pipewire-pulse.conf.d/
cp config/client.conf.d/*                      ~/.config/pipewire/client.conf.d/
cp config/wireplumber.conf.d/*                 ~/.config/wireplumber/wireplumber.conf.d/
cp config/bin/*                                ~/.local/bin/
systemctl --user daemon-reload && systemctl --user restart wireplumber
```

</details>

<details>
<summary><strong>Rebuilding after a PipeWire update</strong></summary>

Each PipeWire update requires rebuilding the patched `.so` files in
`~/.local/lib/spa-0.2-patched/bluez5/`. There are two patches.

**1. HFP mic fix.** The source is your `pipewire-hfp-atbcc-fix` checkout (see below).

```sh
cd pipewire-hfp-atbcc-fix && ./build-and-install.sh
```

This builds `libspa-bluez5.so` with the eSCO patches and installs it to
`~/.local/lib/spa-0.2-patched/bluez5/`. Upstream: pipewire#5506.

**2. SSC codec plugin.** The patch is `config/ssc-pipewire-1.6.8.patch`.

```sh
SSC_UHQ=$PWD
VER=$(pipewire --version | awk '/Compiled with/{print $NF}')
mkdir -p ~/.cache/openssc-build && cd ~/.cache/openssc-build
git clone --depth 1 --branch $VER https://gitlab.freedesktop.org/pipewire/pipewire.git pipewire-$VER
cd pipewire-$VER
git apply "$SSC_UHQ/config/ssc-pipewire-1.6.8.patch"
meson setup build '-Dsession-managers=[]' -Dexamples=disabled -Dtests=disabled
ninja -C build spa/plugins/bluez5/libspa-codec-bluez5-ssc.so
cp build/spa/plugins/bluez5/libspa-codec-bluez5-ssc.so \
   ~/.local/lib/spa-0.2-patched/bluez5/
systemctl --user restart wireplumber
```

The build depends on:

- your extracted `libScalable_Encoder.so`, with its path in `SSCENC_BLOB_SO`
- the native helper at `~/.local/libexec/sscenc/x86_64/`
- openssc's blob helper at `~/.local/libexec/sscenc/aarch64/`, needed for
  `SSCENC_BACKEND=blob` or `tee`

</details>

<details>
<summary><strong>Tools</strong></summary>

| Tool | Purpose |
|------|---------|
| `ssc-switch {aac\|high\|uhq\|uhq291\|uhq152}` | Switch SSC profile (about 15 s Bluetooth reconnect) |
| `ssc-switch {direct\|hires\|normal}` | Switch graph mode (instant, no audio cut) |
| `ssc-switch status` | Show the current `[profile mode]` and codec details |
| `ssc-auto` | Switch graph mode automatically from stream rates (disabled by default) |

</details>

<details>
<summary><strong>Key findings</strong></summary>

- The encoder is a pure codec. It does NOT resample, and its rate parameter only affects bit allocation (F26).
- The buds decode basic-mode SSC at a fixed 48 kHz DAC rate, so native 44100 Hz is not viable (F20).
- Samsung's UHQ bitrate table is 584k, 291k and 152k, NOT 442k and 250k (F11).
- Samsung's "up to 2,304 kbps" marketing figure is the raw PCM ceiling. The real maximum over classic A2DP is 584k (F23).
- bits=34 is a mode flag, not a PCM depth. Buds with capability 0x3e require it (F13).
- The encoder is a fork of fixed-point CELT from libopus v1.1 (F27, F29). Samsung changed it
  with 13 patches and added its own limiter, headroom EQ and adaptive top band. F48
  classifies every exported function.
- The native rebuild produces the same bytes as the blob on every frame tested: about 1.4 M
  frames under qemu, about 140 k on x86_64, and 23 785 live (F46, F47).
- The old UHQ noise came from the input level driving Samsung's in-encoder DRC limiter
  (F39, F43). Feeding plain 24-bit or 16-bit samples fixed it (D33, D34).
- Our decoder decodes, in sync, real frames that a phone sent to the buds, taken from a
  Galaxy A31 btsnoop capture (F50).

</details>

</details>

<details>
<summary><strong>Galaxy A51 (Phase 5)</strong></summary>

A Galaxy A51 (SM-A515F, One UI 5.1, firmware A515FXXU8HWK1) streams UHQ-584 to the Buds3
Pro: 96 kHz E-mode frames of 660 B, 111 packets/s, one frame per packet. Stock, it only does
basic 48k. The user reports it sounds clean, and the frames decode with 0 errors on the PC
(F55, F56). `plan-phase5-a51.md` has the patch table and the test procedure.

<details>
<summary><strong>What it needs</strong></summary>

An unlocked bootloader and Magisk root. Flash only the Magisk-patched
`boot.img` and keep the stock vbmeta, because a custom vbmeta doesn't boot. You also need
two files from firmware you own: the A51's `libbluetooth_jni.so` from the
`com.android.btservices` APEX (sha256 `e2228cc1…6943`) and the S24 Ultra encoder (above).

</details>

<details>
<summary><strong>Build and install</strong></summary>

```sh
tools/a51_build_module.sh
adb push ~/src/ssc-blob/a51/magisk/ssc-uhq-a51-v0.4.zip /data/local/tmp/
adb shell su -c 'magisk --install-module /data/local/tmp/ssc-uhq-a51-v0.4.zip'
adb reboot
```

The zip contains Samsung's code, so keep it to yourself. Building it needs
`aarch64-linux-gnu-{as,ld,objcopy}`, `javac` and `d8` from Google's `r8.jar`.

</details>

<details>
<summary><strong>What the module does at boot</strong></summary>

- It checks that both stock files match the firmware the patch was built for. If not, it mounts nothing.
- It bind-mounts the patched stack (`tools/a51_patch_jni.py`, v14) and the S24U encoder inside zygote's mount namespace, then restarts Bluetooth.
- It watches for an SSC stream set up at 48 kHz. The watcher reconnects the buds and gets UHQ (F57). Expect a few seconds of dropout after connection.

</details>

<details>
<summary><strong>What the patch changes</strong></summary>

- The phone sends and advertises the UHQ2 flag (config 0x0e).
- With UHQ2, the codec, track and encoder rates become 96 kHz. The 96k bitrate table becomes 584/584/291/152k.
- The stack asks the audio HAL for 32-bit PCM and sizes its feeding budget for 4-byte samples.
- It reads, encodes and sends one 864-sample frame per packet. Two frames overflowed the 1005 B MTU.
- The input is shifted right by 8 (Q31 to 2^23) before `ssc_encode`, matching the Linux plugin's `SSCENC_INPUT_SHIFT=0`.
- User sample-rate and bit-depth preferences are ignored for SSC.

</details>

<details>
<summary><strong>Limits</strong></summary>

- The source file's sample rate never changes the mode. AudioFlinger resamples to the active link rate (F56).
- The patch is tied to this firmware. It asserts the stock instruction before patching and fails loudly on another build.
- If zygote restarts without a reboot, the mounts are gone until the next boot.

</details>

</details>

<details>
<summary><strong>Building from scratch</strong></summary>

The commands below assume you cloned the repos (ssc-uhq, openssc, pipewire-hfp-atbcc-fix)
side by side in one working directory and run them from there, unless a step says otherwise.

**Not yet portable.** A few files still contain this machine's paths and the buds' MAC
address: the plugin patch's launcher path, `sscenc-blob-run`, `spa-bluez5-fix.conf` and
`ssc-switch`. `plan-phase4.md` lists their fixes under "Portability" (P1 to P10).

<details>
<summary><strong>Prerequisites</strong></summary>

```sh
sudo pacman -S --needed git meson ninja gcc pkgconf glib2-devel bluez-libs \
  sbc libusb opus liblc3 qemu-user-static aarch64-linux-gnu-gcc
```

</details>

<details>
<summary><strong>Obtaining the encoder</strong></summary>

Samsung's `libScalable_Encoder.so` is proprietary and this repo does not include it. You must
extract it from official firmware for a Samsung device you own.

**Option A, adb from your phone:**

```sh
adb pull /system/lib64/libScalable_Encoder.so libScalable_Encoder.so
```

**Option B, official firmware:**

```sh
samloader download -m SM-S928B -r EUX -o firmware.zip
dump.erofs --cat system/lib64/libScalable_Encoder.so > libScalable_Encoder.so
```

Known working encoders:

- S24 Ultra (S928BXXU6EZIF), sha256 `90c4c1cb...4ce7`, full UHQ support
- Galaxy A31 (A315GDXS5DWK2), sha256 `b923b408...5959`, basic modes only
- Galaxy A51 (A515FXXU8HWK1), sha256 `9248e264...b461`, basic modes only

</details>

<details>
<summary><strong>Building the blob helper (qemu bridge)</strong></summary>

```sh
git clone https://github.com/sachk/openssc && cd openssc
make -C sscenc/blob CROSS=aarch64-linux-gnu-
mkdir -p ~/.local/libexec/sscenc/aarch64 ~/.local/libexec/sscenc/shims
cp sscenc/blob/ssc_blob_helper ~/.local/libexec/sscenc/aarch64/
cp sscenc/blob/shims/*.so ~/.local/libexec/sscenc/shims/
```

</details>

<details>
<summary><strong>Building the PipeWire SSC plugin</strong></summary>

**1. HFP mic fix (optional):**

```sh
git clone https://github.com/abrus861/pipewire-hfp-atbcc-fix
cd pipewire-hfp-atbcc-fix && ./build-and-install.sh
```

**2. SSC codec plugin:**

```sh
SSC_UHQ=$PWD/ssc-uhq
VER=$(pipewire --version | awk '/Compiled with/{print $NF}')
mkdir -p ~/.cache/openssc-build && cd ~/.cache/openssc-build
git clone --depth 1 --branch $VER \
  https://gitlab.freedesktop.org/pipewire/pipewire.git pipewire-$VER
cd pipewire-$VER
git apply "$SSC_UHQ/config/ssc-pipewire-1.6.8.patch"
meson setup build '-Dsession-managers=[]' -Dexamples=disabled -Dtests=disabled
ninja -C build spa/plugins/bluez5/libspa-codec-bluez5-ssc.so
cp build/spa/plugins/bluez5/libspa-codec-bluez5-ssc.so \
   ~/.local/lib/spa-0.2-patched/bluez5/
```

</details>

<details>
<summary><strong>Native encoder (recommended, Phase 4)</strong></summary>

`codec/` rebuilds Samsung's encoder natively. `codec/README.md` describes the sources and build.
Its output is byte-identical to the blob and uses about 2% of a core.

```sh
git -C ssc-uhq submodule update --init
make -C ssc-uhq/codec/native BLOB=/path/to/libScalable_Encoder.so
mkdir -p ~/.local/libexec/sscenc/x86_64
cp ssc-uhq/codec/native/build/ssc_native_helper ~/.local/libexec/sscenc/x86_64/
```

Then add `Environment=SSCENC_BACKEND=native` to `sscenc.conf` and restart WirePlumber.

Two host decoder binaries are available:

- `codec/native/build/ssc_native_roundtrip`
- `codec/native/build/ssc_native_decode`

</details>

<details>
<summary><strong>Installing configs and scripts</strong></summary>

```sh
cd ssc-uhq
mkdir -p ~/.config/systemd/user/wireplumber.service.d \
         ~/.config/pipewire/pipewire.conf.d \
         ~/.config/pipewire/pipewire-pulse.conf.d \
         ~/.config/pipewire/client.conf.d \
         ~/.config/wireplumber/wireplumber.conf.d

cp config/systemd-user/wireplumber.service.d/* ~/.config/systemd/user/wireplumber.service.d/
cp config/systemd-user/ssc-auto.service        ~/.config/systemd/user/
cp config/pipewire.conf.d/*                    ~/.config/pipewire/pipewire.conf.d/
cp config/pipewire-pulse.conf.d/*              ~/.config/pipewire/pipewire-pulse.conf.d/
cp config/client.conf.d/*                      ~/.config/pipewire/client.conf.d/
cp config/wireplumber.conf.d/*                 ~/.config/wireplumber/wireplumber.conf.d/
cp config/bin/ssc-switch config/bin/ssc-auto ~/.local/bin/
chmod +x ~/.local/bin/ssc-switch ~/.local/bin/ssc-auto
cp config/bin/sscenc-blob-run ~/.local/libexec/sscenc/

nano ~/.config/systemd/user/wireplumber.service.d/sscenc.conf
systemctl --user daemon-reload && systemctl --user restart wireplumber
```

</details>

<details>
<summary><strong>Verifying</strong></summary>

```sh
ssc-switch status
pactl list cards | grep SSC
```

</details>

</details>

<details>
<summary><strong>Source under analysis</strong></summary>

The source is `libbluetooth_jni.so` from the Galaxy S26 Ultra Bluetooth APEX
(`com.android.bt.apex`), firmware S948BXXS3AZF4 (official Samsung FUS download).

- libbluetooth_jni.so has sha256 `108a25d0…e0bb` (14.4 MB, aarch64, stripped). The only way
  to identify its SSC functions is through function-name strings they log.

</details>

<details>
<summary><strong>Files</strong></summary>

- `config/` has backed-up configs, scripts and the PipeWire SSC patch.
- `plan.md` has the Phase 1 objectives, tasks and acceptance criteria.
- `plan-phase2.md` covers Phase 2 quality tuning. T5.2, adaptive bitrate, remains.
- `plan-phase3.md` covers Phase 3 AVDTP timing. It is closed as moot per D21 and F20.
- `plan-phase4.md` covers the Phase 4 native codec rebuild. It is complete in scope.
- `plan-phase5-a51.md` covers Phase 5 UHQ support from a Galaxy A51.
- `decisions.md` is the decision log (D1 to D39).
- `findings.md` lists evidence-backed results (F1 to F57).
- `codec/` has the native encoder rebuild, patches and host build.
- `a51-module/` has the Magisk module source and reconnect helper.
- `tools/` has analysis scripts and stack patching tools.

</details>
