<!-- SPDX-License-Identifier: MIT -->
<!-- Copyright (c) 2026 The RadioFoundry Authors -->

# Squelch tail

How to find which between-poll reading ends an FM reception on a given sender, and what thresholds it needs. It takes
the radio, a sender whose tail you want to measure, and a build with `CONFIG_SQL_TUNE=y`
([build-config.md](../build-config.md)). The knobs are rows in **Settings > Talk & listen**, below **Fast squelch**.

Every knob is RAM only: a restart puts it back at the constant it stands in for, so a session cannot leave the radio
tuned to one sender. None of them is written to the codeplug.

## What the cut decides

`radio_sm_sql_fast()` runs every `RADIO_SQL_FAST_MS` while an eligible FM reception is open. It reads the receiver and
cuts the speaker on the first reading that fires; the 25 ms poll still owns the squelch state, the LEDs and the tone
debounce ([radio-features.md](../spec/radio-features.md) 3.6). The readings are independent, and **Fast cut mask** is
the sum of the ones allowed to fire:

| Value | Reading | Fires when |
|---|---|---|
| 1 | carrier | the receiver's own carrier indicator falls after being asserted |
| 2 | level | signal strength collapses: **Fast level drop** alone, or **Fast pair margin** with noise over the close line |
| 4 | turn-off tone | the receiver's turn-off-signal detector reports one (STE mode only) |
| 8 | DCS end | DCS stops while the carrier is still within **STE carrier window** (STE mode only) |
| 16 | CTCSS end | CTCSS stops the same way, for **STE CTCSS reads** reads running (STE mode only) |
| 32 | quiet carrier | the held carrier has had nothing modulating it for **STE quiet time** (STE mode only) |

31 is every reading the stack ships with. 32 is off until asked for: it is the only reading that needs no sub-audio
decode, so it is the one a sender with a short tail leaves time for, and the one a speech pause can also fire.

## The knobs

| Row | Stands in for | Range | What moving it does |
|---|---|---|---|
| Fast cut mask | the readings allowed to cut | 0 to 63 | the table above. Set one value at a time to find which reading a sender actually gives you |
| Fast level drop | `RADIO_SQL_FAST_RSSI_DB` | 1 to 40 dB | how far strength must fall under the held reading to count as the carrier going. Lower cuts sooner and can cut a fade |
| Fast pair margin | `RADIO_SQL_FAST_PAIR_DB` | 0 to 20 dB | the strength margin the paired reading needs when noise is already over the close line |
| STE carrier window | `RADIO_SQL_STE_CARRIER_DB` | 0 to 40 dB | how far the carrier may sag and a tone end still count. Too tight and a sender whose level drops through its own tail is rejected |
| STE CTCSS reads | `RADIO_SQL_STE_CTCSS_OFF_READS` | 1 to 20 | consecutive fast reads without CTCSS before its end counts. Each read is `RADIO_SQL_FAST_MS` |
| Tone off polls | `RADIO_TONE_OFF_POLLS` | 1 to 40 | how many missing 25 ms polls call a tone gone. It is also the window the DCS and CTCSS end readings live in: they want the raw flag down while the debounced one is still up, so this is how long after the code stops they can still fire |
| STE quiet depth | the quiet carrier reading | 0 to 30 dB | how far under the close line the noise reading must sit to count as nothing on the carrier |
| STE quiet time | the quiet carrier reading | 0 to 2000 ms | how long it must stay there. Longer than the gaps in speech, shorter than the sender's hang |

**Fast open lead** and **Fast quiet hold** are above them and are not part of this switch: they belong to the speaker
path, not the cut ([radio-features.md](../spec/radio-features.md) 3.6).

## Method

1. Put the channel's squelch and sub-audio where you normally run them, and **Fast squelch** on STE.
2. Set **Fast cut mask** to 1 and listen to ten tails from the sender. A reading that never fires leaves the 25 ms
   poll to close, which is the tail you hear with Fast squelch off.
3. Repeat with 2, 4, 8, 16, each on its own. Each run tells you whether that reading reaches the sender at all, and
   how early.
4. For a reading that fires sometimes, move its threshold: the window for a tone end, the drop for the level, the
   reads for CTCSS. A reading that goes from half the tails to all of them was being rejected by its threshold, not
   missing.
5. Set the mask back to the sum of the readings that worked, and listen for a reading that cuts valid audio.

A reading that fires on no sender is not worth its threshold; one that fires on every sender of one kind is a
candidate for the shipped constant.

## What a sender gives you

A handheld's turn-off sequence holds the carrier with the code off for some 200 ms, which is longer than a sub-audio
detector takes to report ([radio_sm.h](../../core/radio/radio_sm.h)), so the DCS, CTCSS and turn-off-tone readings all
have room. A repeater controller that simply unkeys stops the code and the carrier within tens of milliseconds, and
one DCS word is 23 bits at 134.4 Hz, 171 ms: no sub-audio reading can report inside that. What such a repeater does
give is its own input's drop, some way before its carrier goes, which is what the quiet carrier reading reads.

To see what a sender gives before changing anything, read the receiver through the reception's end with the debug
link: `tools/rfoundry_debug.py reg <chip> <reg>` ([debuglink.md](../spec/debuglink.md) 3.7). The lead between a status
bit moving and the carrier going is all the cut has to work with.

## Afterwards

The knobs are a measurement, not a setting. When a sender's thresholds are known, they go into the constants in
[core/radio/radio_sm.h](../../core/radio/radio_sm.h) with the reading they came from, and this switch goes off.
