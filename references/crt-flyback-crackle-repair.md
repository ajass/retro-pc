# CRT Flyback Transformer Crackling/Clicking — Repair Reference

Source: Reddit r/crtgaming post by u/pletoa (Oct 2025)
https://www.reddit.com/r/crtgaming/comments/1nyjxc4/clicking_electric_sound_and_image_flickering_from/

## Symptom

CRT monitor makes a periodic electric clicking/crackling sound (every ~2 minutes)
accompanied by image flicker. In the source post this was a 1999 LG CRT that had
been stored on carpet in a room with a broken window (humidity/temperature
swings) for ~15 years.

## Cause

The flyback transformer (FBT, also called line output transformer or LOPT) is
arcing — high-voltage electricity leaking through accumulated dust and/or
moisture. CRTs build up significant dust over time, and humidity makes the
problem worse. The dust creates conductive paths for the high voltage (up to
30,000V on some models) to arc across.

## Repair Procedure (from u/SWAG-MASTER_69)

SAFETY FIRST: CRT flyback circuits carry up to 30,000V at the anode cap. This
voltage can be lethal. The anode MUST be discharged before any internal work.

### Step 1 — Discharge the anode cap

- Turn off the CRT and unplug from power.
- Discharge the anode cap (the suction cup on top of the tube).
  - Most CRTs self-discharge after being off, but cheaper or older models may
    not. Do not assume — discharge manually.
  - Method: insulated screwdriver with a wire connected to the CRT's ground
    strap (dag ground). Slide the screwdriver under the anode cap suction cup
    until it touches the metal clip, hold for a few seconds to drain residual
    charge.
  - There are many YouTube tutorials for this procedure. Search "CRT anode
    discharge" for visual guides.

### Step 2 — Clean the anode cap area

- Clean the area around the anode cap, both inside and outside the cap.
- Use isopropyl alcohol (IPA, 90%+) or similar electronics-safe solvent.
- Remove all dust and residue from the cap surface and the tube glass around it.

### Step 3 — Clean the flyback transformer

- Use a light, soft brush and a powerful air blower (pocket air blower or canned
  air) to thoroughly clean:
  - The flyback transformer body itself
  - Its cables (anode lead, focus/screen voltage leads)
  - The motherboard area directly under the flyback (flybacks sit slightly above
    the board and accumulate dust in the gap underneath)

### Step 4 — Inspect solder joints (optional, rare)

- Check the solder points of the flyback transformer on the underside of the
  motherboard for cracks or cold solder joints.
- This is a rare cause but worth checking if cleaning does not resolve the
  issue. Resolder any cracked joints.

### Step 5 — Reassemble and test

- Reconnect everything, power on, and observe. The clicking/flicker should be
  gone after a thorough cleaning.

## Tools and Materials

| Item | Purpose |
|------|---------|
| Insulated screwdriver | Anode discharge |
| Wire (with alligator clips) | Grounding the screwdriver to CRT dag ground |
| Isopropyl alcohol 90%+ | Cleaning anode cap and surrounding area |
| Soft brush | Loosening dust from flyback and board |
| Canned air or pocket air blower | Blowing out loosened dust |
| Safety glasses | Eye protection (recommended) |

## Key Components to Identify

- **Flyback transformer (FBT)** — the large transformer with the thick red anode
  lead going to the top of the CRT tube. Usually the largest component on the
  board near the back of the tube.
- **Anode cap** — the rubber suction cup on top of the CRT tube, connected to
  the flyback by a thick red high-voltage wire. This is where the 30kV lives.
- **Dag ground** — the conductive coating on the outside of the CRT tube
  (graphite), connected to the chassis ground strap. Used as the discharge path.

## Notes

- This procedure applies to any CRT with flyback crackling, not just the LG
  model in the source post.
- If the monitor was stored in a humid environment, let it fully dry before
  powering on after cleaning. IPA evaporates quickly; wait 15-30 minutes after
  cleaning to be safe.
- The original poster had not yet completed the repair as of the last comment
  update — no follow-up confirmation that the fix worked. However, the
  commenter (u/SWAG-MASTER_69) reports never having this problem return after
  a proper cleaning.
- If cleaning does not resolve the issue, the flyback transformer itself may be
  internally degraded (insulation breakdown) and require replacement. This is
  more common in units stored in high humidity for long periods.