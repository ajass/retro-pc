# Retro Stream PC Build Plan
# HP EliteDesk Mini G3 + OSSC + AVerMedia GC551G2

## Hardware Inventory

| Component | Model | Status |
|-----------|-------|--------|
| Stream PC | HP EliteDesk Mini G3 (i5-7500T, 16GB RAM, 128GB SSD) | Owned |
| Scaler | Kaico OSSC v1.8 (native VGA, audio embedding) | Ordered |
| Capture card | AVerMedia Live Gamer Extreme 3 (GC551G2) | Owned |
| Microphone | User-owned | Owned |
| Camera | User-owned | Owned |
| VGA cable | Male-to-male HD15, 6ft | Needed (~$5-10) |
| Audio splitter | 3.5mm 1-male-to-2-female Y-splitter | Needed (~$5) |

## Storage Budget (128GB SSD)

| Item | Size |
|------|------|
| Windows 10 install | ~20-25GB |
| OBS + drivers + AVerMedia software | ~2GB |
| OBS scenes/overlays/assets | ~1GB |
| Available for local VOD recording | ~100GB |
| Local VOD at 6Mbps CBR | ~2.7GB/hour |
| Recording capacity | ~35 hours |

Strategy: Delete local recordings after each stream, or offload to TrueNAS
(/mnt/pool8tb/users/aaron) if you want to keep them. Twitch saves VODs
automatically for affiliate accounts.

---

## Phase 1: Windows 10 Install and Optimization

### 1.1 Install Windows 10

1. Create a Windows 10 install USB using the Microsoft Media Creation Tool
   on another PC (the Mini may not have an optical drive)
2. Boot the Mini from USB (press F10 or Esc during boot for boot menu on HP)
3. Install Windows 10 Pro (or Home — Pro not required for a stream box)
4. During install, delete all existing partitions and let Windows create
   a fresh layout on the 128GB SSD
5. Skip bloatware — do not install HP's management tools, antivirus trials,
   or office software. This is a dedicated appliance.

### 1.2 Windows Updates and Drivers

1. Run Windows Update fully. Install all updates. Reboot. Repeat until
   no more updates appear.
2. The i5-7500T's Intel HD Graphics 630 driver should come through
   Windows Update. Verify:
   - Right-click desktop -> Display Settings -> Advanced Display Settings
   - Confirm "Intel(R) HD Graphics 630" is listed
   - If not, download from Intel's site: Intel Driver Support Assistant
3. Do NOT install third-party driver updaters (Driver Booster, etc.)

### 1.3 Storage Optimization (Critical for 128GB)

1. Disable Hibernation (frees ~4-8GB):
   Open Command Prompt as Administrator, run:
   powercfg -h off

2. Disable System Restore (frees ~5-10GB):
   Control Panel -> System -> System Protection -> Configure -> Disable

3. Set virtual memory to a fixed size:
   Control Panel -> System -> Advanced -> Performance Settings ->
   Advanced -> Virtual Memory -> Change
   - Uncheck "Automatically manage"
   - Select Custom size: 4096 MB initial, 4096 MB maximum
   - This prevents the pagefile from growing and eating SSD space

4. Run Disk Cleanup:
   - Search "Disk Cleanup" in Start menu
   - Select C: drive
   - Click "Clean up system files"
   - Check everything except Downloads
   - Delete

5. Disable Windows Search indexing (saves CPU and disk I/O during streams):
   Services -> Windows Search -> Stop, then set to Disabled

6. Uninstall any pre-installed bloatware (McAfee trial, HP tools, etc.)

After optimization, you should have ~100GB free.

### 1.4 Power Settings

1. Control Panel -> Power Options -> Create a Power Plan
2. Name it "Streaming"
3. Set:
   - Display: Never turn off
   - Sleep: Never
   - Hard disk: Never turn off
4. USB selective suspend: DISABLED (critical — the GC551G2 must not
   lose USB power mid-stream)
5. PCI Express Link State Power Management: Off

---

## Phase 2: Capture Card Setup

### 2.1 Install GC551G2

1. Download the latest GC551G2 drivers and AVerMedia Streaming Center
   from avermedia.com/product-detail/GC551G2 -> Download section
2. Install AVerMedia Streaming Center (provides firmware updates and
   device management)
3. Check for firmware updates in Streaming Center. Install if available.
4. Connect the GC551G2 to a USB 3.0 port on the Mini (use the blue
   USB-A port, NOT USB 2.0)
5. Connect HDMI from OSSC output to GC551G2 HDMI input
6. Verify in Streaming Center that the device is detected and shows
   an input signal (when the OSSC is powered on and receiving video)

### 2.2 OBS Capture Card Source

1. In OBS, add a new source -> Video Capture Device
2. Select "AVerMedia Live Gamer Extreme 3" (or similar GC551G2 name)
3. Settings:
   - Resolution: Device Default (let the card handle it)
   - Video Format: Default
   - Buffering: None (lowest latency)
4. Do NOT use the AVerMedia Streaming Center for streaming. Use OBS.
   Streaming Center is only for firmware updates and device management.

---

## Phase 3: OBS Installation and Configuration

### 3.1 Install OBS Studio

1. Download OBS Studio from obsproject.com
2. Install to default location
3. Do NOT install OBS Classic or OBS Multiplatform — Studio is current

### 3.2 QuickSync Encoder Setup

This is the critical optimization for the i5-7500T.

1. Open OBS -> Settings -> Output
2. Set Output Mode to "Advanced"
3. On the Streaming tab:
   - Audio Encoder: AAC
   - Video Encoder: Intel QuickSync H.264
     (If this does not appear, the Intel graphics driver is missing
      or the iGPU is disabled in BIOS. Reinstall Intel HD Graphics 630
      driver from Intel's site.)
   - Rate Control: CBR (Constant Bitrate)
   - Bitrate: 6000 Kbps (Twitch affiliate max)
   - Keyframe Interval: 2 seconds
   - Target Usage: Quality (or Balanced if CPU struggles)
   - Profile: High
   - B-frames: 2

4. On the Recording tab (for local VODs):
   - Video Encoder: Intel QuickSync H.264
   - Rate Control: VBR
   - Bitrate: 10000-15000 Kbps (higher quality for local files)
   - Keyframe Interval: 2 seconds
   - Recording Format: MP4 (not MKV — easier to work with)
   - Recording Path: D:\Recordings or a folder on C: with enough space

### 3.3 Video Settings

1. OBS -> Settings -> Video
2. Base (Canvas) Resolution: 1920x1080
3. Output (Scaled) Resolution: 1920x1080
   (Retro content will be small within this canvas — you will use
    OBS scenes to position and scale the capture card source)
4. Downscale Filter: Lanczos (best quality, CPU light for retro content)
5. FPS: 60

### 3.4 Audio Settings

1. OBS -> Settings -> Audio
2. Sample Rate: 48 kHz
3. Channels: Stereo
4. Desktop Audio: Default
5. Mic/Auxiliary Audio: your USB mic

Audio routing in OBS:
- The GC551G2 brings in game audio via HDMI (embedded by the OSSC)
- OBS treats this as "Desktop Audio" or as audio attached to the
  Video Capture Device source
- Your USB mic is a separate audio input
- OBS mixes both and sends to Twitch

To verify game audio is captured:
- In OBS, click the gear icon next to the capture card source in
  the Audio Mixer -> Advanced Audio Properties
- Ensure the GC551G2 audio is set to "Monitor and Output" or
  "Output Only" (do NOT set to Monitor Only — that would mute it
  on the stream)

### 3.5 Scene Setup for Retro Streaming

Create scenes:

Scene 1: "Retro Full Screen"
- Video Capture Device (GC551G2) scaled to fill 1920x1080 canvas
- Position: centered, scaled to fit (retro content will have black
  bars on sides for 4:3 content — this is correct and expected)

Scene 2: "Retro + Webcam"
- Video Capture Device (GC551G2) positioned left or full
- Video Capture Device (webcam) as small overlay in corner
- Optional: border or shadow on webcam overlay

Scene 3: "Starting Soon" / "BRB"
- Static image or video loop
- No capture card source

Scene 4: "Chat / Intermission"
- Browser source pointing to your Twitch chat URL
- Optional background image

### 3.6 Twitch Connection

1. OBS -> Settings -> Stream
2. Service: Twitch
3. Server: Choose the closest to Portland, OR (usually
   US West: Seattle or Portland if available)
4. Stream Key: Get from Twitch dashboard
   (twitch.tv -> Creator Dashboard -> Settings -> Stream)
5. Connect

---

## Phase 4: OSSC Configuration for Retro PCs

### 4.1 First-Time Setup

1. Power on the OSSC. The LCD should show firmware version.
   Verify it shows an "a" suffix (e.g., "0.83a") indicating
   audio-capable firmware.
2. Press the remote button for AV3 (VGA input). The LCD should
   show "AV3 - RGBHV".
3. Connect retro PC VGA to OSSC AV3.
4. Connect retro PC audio (Y-splitter leg B) to OSSC AV3 audio in.
5. Connect OSSC HDMI out to GC551G2 HDMI in.

### 4.2 Settings for 640x480 Win98 (60Hz)

This is the easy case — standard VGA, 60Hz, no timing issues.

- Input: AV3 - RGBHV
- Line multiplication: Line2x (480p output) or Line5x (1080p output)
- Line5x gives best quality for streaming (1080p to capture card)
- TX mode: HDMI
- Sampler: Auto or VESA 1x
- Scanlines: Optional, your preference (start with Auto, adjust
  intensity to taste)

### 4.3 Settings for 320x200 / 720x400 DOS (70Hz)

This is the problematic case. Two approaches:

APPROACH A — Try VRR passthrough first (your GC551G2 supports VRR):
- Input: AV3 - RGBHV
- Line multiplication: Line2x
- TX mode: HDMI
- Sampler: Auto
- If OBS shows a picture, you are done. The GC551G2's VRR input
  accepted the 70Hz signal.

APPROACH B — Timing conversion (if VRR passthrough fails):
- Input: AV3 - RGBHV
- Sampler: 480p in VESA 1x
- Allow upsample2x: On
- 384p proc: Line2x
- 480p/576p proc: Line2x
- TX mode: DVI
- This forces the OSSC to sample the 70Hz signal at 480p VESA
  timing, producing a ~60Hz output the capture card accepts.

### 4.3 Settings for 800x600

- Input: AV3 - RGBHV
- Line multiplication: Line2x (1600x1200 output) or Line3x
- TX mode: HDMI
- May need manual timing adjustment via the remote menu:
  - Menu -> H-Sampler -> adjust until image is centered
  - Menu -> Line5x Opt. -> Generic 4:3

### 4.4 Settings for 1024x768

- Input: AV3 - RGBHV
- Line multiplication: Line2x (2048x1536 — may exceed capture
  card max) or passthrough
- If the capture card cannot accept the line-doubled resolution,
  use passthrough mode (1x) and let OBS scale it
- TX mode: HDMI

### 4.5 Profile Saving

The OSSC has 16 profile slots. Save one for each resolution/machine:
1. Configure settings for a resolution
2. Press Profile Load on remote -> select empty slot -> hold to save
3. Name profiles mentally: "Win98-640", "DOS-320", "DOS-text", etc.
4. When switching machines or resolutions, load the matching profile

---

## Phase 5: Complete Wiring Diagram

```
RETRO PC
├── VGA out ──────────────────────> OSSC AV3 (VGA in)
├── 3.5mm audio out ──> Y-splitter
│     ├── Leg A ─────> Headphones / speakers (YOU hear game, zero latency)
│     └── Leg B ─────> OSSC AV3 audio in (3.5mm)
│
OSSC v1.8
├── AV3: VGA in (from retro PC)
├── AV3 audio in: 3.5mm (from Y-splitter leg B)
├── HDMI out ─────────────────────> GC551G2 HDMI in
│     (carries video + embedded audio)
│
AVerMedia GC551G2
├── HDMI in (from OSSC)
├── USB 3.0 out ──────────────────> HP EliteDesk Mini (USB 3.0 port)
│
HP EliteDesk Mini G3
├── USB 3.0: GC551G2 (capture card)
├── USB: Microphone
├── USB: Camera
├── Display: Monitor for OBS preview
├── Network: Ethernet (preferred) or WiFi
│
OBS Studio
├── Source 1: Video Capture Device (GC551G2) — game video + audio
├── Source 2: Video Capture Device (camera) — webcam overlay
├── Audio Input: USB mic — commentary
├── Encoder: Intel QuickSync H.264
├── Output: Twitch (6Mbps CBR, 1080p60)
└── Local Recording: MP4 to SSD (optional, ~2.7GB/hour)
```

---

## Phase 6: Pre-Stream Checklist

Run through this before every stream:

1. Power on OSSC, verify LCD shows correct input and firmware version
2. Power on retro PC, verify OSSC detects signal (green LED, no red LED)
3. Verify GC551G2 shows input signal in OBS (capture card source not black)
4. Verify game audio in OBS audio mixer (bars moving when game plays sound)
5. Verify mic audio in OBS audio mixer (bars moving when you speak)
6. Verify webcam source is live
7. Test stream: Start Streaming -> check Twitch dashboard for video/audio
8. Check bitrate: OBS stats should show ~6000 Kbps, 0 dropped frames
9. If dropped frames > 1%: reduce bitrate to 4500 Kbps, test again
10. Load correct OSSC profile for the machine/resolution you are using

---

## Phase 7: Troubleshooting

### No picture in OBS from capture card
- Check USB connection (must be USB 3.0, blue port)
- Check HDMI cable from OSSC to GC551G2
- Check OSSC is powered on and showing signal
- Try changing OSSC TX mode from HDMI to DVI and back
- Restart OBS

### No game audio in OBS
- Verify OSSC audio firmware (must be "-aud" variant, LCD shows "a" suffix)
- Verify Y-splitter leg B is connected to OSSC AV3 audio in
- In OBS, check Advanced Audio Properties for the capture card source
- If audio is not embedded in HDMI, connect Y-splitter leg B directly
  to GC551G2 Line In (3.5mm) instead

### Dropped frames
- Check network: use Ethernet, not WiFi
- Reduce bitrate from 6000 to 4500 Kbps
- Close browser tabs and other applications
- Check Windows Task Manager for CPU usage — if >80%, reduce
  OBS scene complexity (fewer sources, simpler overlays)

### 70Hz DOS modes show black screen
- Try Approach A (VRR passthrough) first
- If that fails, switch to Approach B (timing conversion settings)
- If both fail, try OSSC passthrough mode (1x, no line doubling)
  and let OBS scale the 480p input
- Last resort: the OSSC Pro ($450) has a scaler mode that converts
  any input to standard 60Hz

### OSSC shows "NO SYNC"
- Check VGA cable connection
- Check that retro PC is powered on and outputting video
- Check that the OSSC input is set to AV3 - RGBHV (not RGBs or YPbPr)
- Some old VGA cards output unusual sync — try AV3 - RGBs instead

---

## Hardware Inventory (Updated)

| Item | Cost | Status |
|------|------|--------|
| HP EliteDesk Mini G3 (i5-7500T, 16GB, 128GB SSD) | $0 | Owned |
| Kaico OSSC v1.8 (native VGA, audio embedding) | ~$130-160 | Ordered |
| AVerMedia Live Gamer Extreme 3 (GC551G2) | $0 | Owned |
| Microphone | $0 | Owned |
| Camera | $0 | Owned |
| VGA cable (male-to-male, 6ft) | ~$7 | Needed |
| 3.5mm Y-splitter (1M-to-2F, UGREEN) | ~$6 | Needed |
| **Total remaining (cables)** | **~$13** | |

## Garage Bench Organization (Updated)

| Item | Cost | Status |
|------|------|--------|
| Wall Control 4ft pegboard kit, black (panels + hooks) | ~$55 | Needed |
| Xpatee 2-pack cable management tray, 31.4" metal mesh | ~$24 | Ordered |
| Wall shelf brackets (Home Depot or 3D printed) | ~$5-10 | Needed |
| 3D printed pegboard hooks/accessories (Wall Control compatible) | Filament | As needed |
| **Total remaining (bench)** | **~$60-65** | |

### Bench Layout

Wall space: 6ft wide x 2.5ft tall, power rail mounted at top.

Top zone (below power rail):
  Xpatee mesh trays (2x 31.4", clamped to power rail or wall-mounted)
  — power supplies, OSSC, GC551G2, zip-tied in place

Middle zone:
  Wall Control pegboard, 4ft wide x 32" tall
  Hooks for: tools, VGA cables, audio cables, adapters, screwdrivers
  3D printed custom holders for: retro components, ISA cards, RAM sticks
  STL files: https://www.printables.com/model/53629-wall-control-hooks

Bottom zone (above bench surface):
  Shallow shelf or 3D printed brackets + board
  For parts bins, anti-static bags, small components

### Links

Pegboard (Wall Control 4ft kit, black):
  https://www.amazon.com/Organizer-Wall-Control-Toolboard-Accessories/dp/B00BR33M7W

Pegboard (Wall Control 32x16 single panel, black):
  https://www.amazon.com/Wall-Control-Pegboard-Black-Metal/dp/B00ALYYFXI

Pegboard hooks (Wall Control 52-piece assortment):
  https://www.amazon.com/wall-control-hooks/s?k=wall+control+hooks

Pegboard brackets (Wall Control slotted bracket pair):
  https://www.amazon.com/Wall-Control-10-CN-104-Pegboard-Accessory/dp/B00YXOI7RW

3D printable Wall Control hooks (free STL):
  https://www.printables.com/model/53629-wall-control-hooks

More Wall Control compatible 3D prints:
  https://www.printables.com/search?q=wall+control+pegboard

VGA cable (6ft, male-to-male, Cable Matters):
  https://www.amazon.com/Cable-Matters-Ferrites-SVGA-Available/dp/B0087OV77G

3.5mm Y-splitter (1 male to 2 female, UGREEN):
  https://www.amazon.com/UGREEN-Splitter-Extension-Earphone-Compatible/dp/B00LM0ZGK6