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

## Additional Causes and Prevention (from CRT repair community)

The flyback transformer is not always the culprit. Other sources of the same
crackling/arcing symptom:

### CRT Socket (Neck Socket)

- Humidity or corrosion on the CRT socket (the plastic socket that plugs onto
  the neck of the tube, NOT the whole neck board) can cause arcing.
- TV repair trade practice: replace the CRT socket (just the plastic socket
  part) at the slightest incidence of arcing or corrosion. Do not try to clean
  and reuse a corroded socket — replace it.
- Leaky CRT sockets are a known cause of EEPROM data corruption in household
  TVs. The RF noise from the arcing interferes with sensitive circuitry and can
  corrupt EEPROM data. If you reprogram or replace the EEPROM without replacing
  the CRT socket, the corruption will recur.

### Anode Cap (Additional Detail)

- A dirty or incorrectly fitted anode cap can cause the same arcing. Dust is
  hygroscopic — it absorbs moisture and creates a low-resistance path from the
  2nd anode to ground when damp.
- After cleaning the anode cap and its seating area, apply a thin layer of
  vaseline or silicone sealant around the cap to prevent moisture ingress.
  This is especially important in humid climates.
- Ensure the anode cap is properly seated and making full contact. A cap that
  is loose or tilted will arc regardless of cleanliness.

### Diagnostic Approach

When the crackling persists after flyback cleaning, check in this order:
1. CRT socket — inspect for corrosion, green deposits, or burn marks. Replace
   the socket if any are found.
2. Anode cap — verify clean seating, apply vaseline/silicone sealant.
3. Flyback transformer — if both socket and anode cap are ruled out, the FBT
   itself may have internal insulation breakdown and need replacement.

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
- If cleaning does not resolve the issue, consider the additional causes above
  (CRT socket, anode cap sealing) before assuming the flyback transformer
  itself is internally degraded. Internal FBT insulation breakdown requiring
  replacement is more common in units stored in high humidity for long periods,
  but socket and anode cap issues are more common overall.