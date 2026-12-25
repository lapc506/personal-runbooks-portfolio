# YouTube stutter on AMD Vega 11 → AV1 has no hardware decoder, Chrome VAAPI is off, GPU idles at 200 MHz

YouTube video freezes for a few milliseconds at random moments even at 1080p, and GNOME Resources shows the GPU usage spiking in sawteeth while the video decoder meter stays at 0%. The network is fine and the buffer is healthy. The cause is a chain of three things: YouTube serves AV1 because Chrome reports software AV1 support, the Vega 11 integrated GPU has no AV1 hardware decoder so the stream is decoded on the CPU, and each frame burst starts at the 200 MHz idle GPU clock and misses its vsync deadline before the clock ramps up.

## Symptom

Observed 2026-12-24 on Ubuntu (kernel 7.0.0-43), GNOME Wayland, Google Chrome 154, AMD Radeon Vega 11 Graphics (Picasso APU, shared system RAM):

1. YouTube playback hitches for milliseconds; the picture repeats a frame.
2. GNOME Resources shows bursty GPU usage spikes (avg ~42%) with `video decoder: 0%` and `video encoder: 0%` the whole time.
3. "Use hardware acceleration when available" is ON in `chrome://settings/system`, yet nothing improves.
4. One Chrome renderer averages most of a CPU core during playback.

Settings screenshot evidence (YouTube → stats for nerds, before the fix):

```
Viewport / Frames   1465x824 / 19 dropped of 8174
Current / Optimal   1920x1080@25 / 1920x1080@25
Codecs              av01.0.08M.08 (399) / opus (251)
Buffer Health       30.28 s
Connection Speed    ~103261 Kbps
```

## Evidence

```bash
# Integrated GPU, shared memory APU
lspci | grep -i vga
# 0c:00.0 VGA compatible controller: AMD/ATI Picasso/Raven 2 [Radeon Vega Series] (rev d8)

glxinfo | grep renderer
# OpenGL renderer string: AMD Radeon Vega 11 Graphics (radeonsi, raven, ACO, ...)

# VAAPI driver and decoders exist on this system
ls /usr/lib/x86_64-linux-gnu/dri/radeonsi_drv_video.so
gst-inspect-1.0 vah264dec   # VA-API H.264 Decoder in AMD Radeon Vega 11 Graphics
gst-inspect-1.0 vah265dec   # VA-API H.265 Decoder in AMD Radeon Vega 11 Graphics
gst-inspect-1.0 vavp9dec    # VA-API VP9 Decoder in AMD Radeon Vega 11 Graphics
# note: there is no AV1 VAAPI decoder element result for Vega 11

# Chrome was launched bare (no VAAPI flags)
tr '\0' ' ' < /proc/$(pgrep -f 'type=gpu-process' | head -n1)/cmdline

# GPU clocks idle at the lowest level
cat /sys/class/drm/card*/device/pp_dpm_sclk
# 0: 200Mhz *
# 1: 700Mhz
# 2: 1400Mhz
```

The stats-for-nerds overlay is the fastest discriminator: codec `av01` means AV1, `vp09` means VP9, `avc1` means H.264. Dropped frames with a healthy buffer (tens of seconds) and no network activity rule out bandwidth.

## Root cause

1. **AV1 has no hardware decoder on Vega 11.** The VCN decode block in Picasso/Raven supports H.264, HEVC and VP9, but not AV1. Chrome still reports software AV1 support, so YouTube picks AV1 at 1080p and the whole decode lands on the CPU.
2. **Chrome on Linux does not enable VAAPI by default in this setup.** The "hardware acceleration" toggle in settings controls compositing, not video decode. Without the VAAPI feature flags, even VP9/H.264 stay on the CPU and the GPU decoder meter stays at 0%.
3. **Idle clock ramp lag.** Video work arrives in per-frame bursts. At 200 MHz a burst overruns the 16.7 ms vsync budget at 60 Hz, the compositor repeats the previous frame (the visible freeze), the clock finally ramps to 700/1400 MHz, the burst finishes instantly, and the clock falls again. That sawtooth is the spike pattern in Resources.

Trying `--disable-features=Av1Decoder` does not fix it on Chrome 154: the codec in stats stayed `av01`. The feature name no longer applies.

## Diagnose

```bash
# 1. What codec is YouTube actually serving? (stats for nerds overlay)
#    av01 = AV1 (bad on Vega 11)   vp09 = VP9 (good)   avc1 = H.264 (good)

# 2. Is VAAPI present and does it expose VP9/H.264 decode?
gst-inspect-1.0 vavp9dec vah264dec

# 3. Did Chrome start with VAAPI flags?
tr '\0' ' ' < /proc/$(pgrep -f 'type=gpu-process' | head -n1)/cmdline

# 4. Which clock level is the GPU sitting at?
grep -H . /sys/class/drm/card*/device/pp_dpm_sclk /sys/class/drm/card*/device/pp_dpm_mclk
```

## Fix

### 1. Persist VAAPI flags in the Chrome launcher

User-level desktop entry wins over `/usr/share/applications`:

```bash
cp /usr/share/applications/google-chrome.desktop ~/.local/share/applications/google-chrome.desktop
python3 - <<'PY'
import os
p = os.path.expanduser('~/.local/share/applications/google-chrome.desktop')
s = open(p).read()
flags = ' --enable-features=VaapiVideoDecodeLinuxGL,VaapiVideoDecodeLinuxZeroCopyGL,VaapiVideoDecoder,VaapiIgnoreDriverChecks'
s = s.replace('Exec=/usr/bin/google-chrome-stable %U', 'Exec=/usr/bin/google-chrome-stable' + flags + ' %U')
s = s.replace('Exec=/usr/bin/google-chrome-stable --incognito', 'Exec=/usr/bin/google-chrome-stable' + flags + ' --incognito')
s = s.replace('Exec=/usr/bin/google-chrome-stable\n', 'Exec=/usr/bin/google-chrome-stable' + flags + '\n')
open(p, 'w').write(s)
PY
update-desktop-database ~/.local/share/applications
```

Restart Chrome once so the flags take effect; verify with the `/proc/<gpu-pid>/cmdline` check above. Unknown feature names in `--enable-features` are ignored, so extra historical flag names are harmless.

### 2. Block AV1 in YouTube with enhanced-h264ify

Install `enhanced-h264ify` from the Chrome Web Store (one click; Chrome requires the gesture). Its defaults block VP9 too and leave only H.264. Configure the popup as:

- **Block AV1: ON**
- **Block VP9: OFF**
- Block h264: OFF (H.264 stays as a permitted fallback)

Reload the video. Stats must now show `vp09…` instead of `av01…` at the same resolution. VP9 profile 0 decodes in hardware on Vega 11 via VAAPI.

### 3. Raise the minimum GPU clocks (optional, test first)

Requires root. On this machine prefer `pkexec` over `sudo`; find the card node first (`card0` vs `card1` varies):

```bash
CARD=/sys/class/drm/card1/device   # adjust to the card that has pp_dpm_sclk
pkexec sh -c "echo manual > $CARD/power_dpm_force_performance_level"
pkexec sh -c "echo 1 > $CARD/pp_dpm_sclk"    # 200 -> 700 MHz floor
pkexec sh -c "echo 2 > $CARD/pp_dpm_mclk"    # memory floor 933 MHz (level 3 = 1067 MHz)
```

Writing a clock level while the performance level is still `auto` fails with `I/O error`; set `manual` first. The setting lasts until reboot or driver reload. Persisting it needs a systemd unit or udev rule, which is out of scope for the oneshot test.

## Verify

1. Stats for nerds: codec shows `vp09` (or `avc1`), resolution unchanged (1080p).
2. Dropped-frame counter: compare against the pre-fix baseline (19 dropped of 8174 frames at 25 fps ≈ 5.5 min). After a few minutes the counter should stay near its startup value instead of climbing.
3. Instant CPU, not lifetime average: `top -p <renderer-pid> -p <gpu-pid>` a few seconds in settles around 10–20% per process instead of a renderer pinned near a full core.
4. GNOME Resources during playback: the video decoder meter should move in bursts instead of sitting at 0%, and the GPU clock should no longer sit at 200 MHz under load.

## Rollback

- Launcher: delete `~/.local/share/applications/google-chrome.desktop` (the system entry takes over again), then restart Chrome.
- Extension: uncheck **Block AV1** in the enhanced-h264ify popup, or remove the extension.
- Clocks: `pkexec sh -c "echo auto > $CARD/power_dpm_force_performance_level"`.

## If it recurs

1. Re-check the codec first. If stats show `av01` again, the extension was removed or its settings reset; if they show `vp09` but drops climb, look at sustained load (other tabs, extensions) with `top` instant percentages.
2. AV1 streams outside YouTube still decode on the CPU on this GPU. That is a hardware limit, not a settings bug; cap the resolution or accept software decode there.
3. After a kernel/Mesa update, re-run the `gst-inspect-1.0 vavp9dec` check; a missing element means the VAAPI driver stack changed and Chrome flags alone will not help.
