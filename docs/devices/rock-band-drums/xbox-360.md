# Xbox 360 Rock Band Drums

## Controller Info

- XInput type: Gamepad (1)
- XInput subtype: Drumkit (8)
- RB1 drumkit stick "hardware IDs":
    - Vendor ID (left stick X): `0x0000`
    - Product ID (left stick Y): `0x0000`
    - Revision (right stick X): `0x0000`
    - Note that *all* of the axis capabilities are zero on RB1 drumkits, not just the ones used for IDs.
    - These are necessary for disambiguation between RB and GH kits; see the paragraph below for more details.
- ION Drum Rocker stick hardware IDs:
    - Vendor ID (left stick X): `0x15E4`
    - Product ID (left stick Y): `0x0130`
    - Revision (right stick X): `0x0100`

Note that Rock Band and Guitar Hero drums share the same subtype, and can't be distinguished off of that alone, so alternative methods of detection are required:

- Rock Band 2/3 drumkits set the Force Feedback flag in their capabilities.
- Rock Band 1 drumkits set all 0s for the trigger and stick capabilities.
- Guitar Hero drumkits do neither of these.

## Input Info

This device uses the standard Xbox 360 report format, [documented here](../../Base%20Reports/Xbox%20360.md). Refer to that document for the base layout.

Face buttons work like a standard Xbox 360 controller.

Pads and cymbals:

| Action        | Input                         |
| :-----        | :----                         |
| Red pad       | B + Right stick click         |
| Yellow pad    | Y + Right stick click         |
| Blue pad      | X + Right stick click         |
| Green pad     | A + Right stick click         |
| Yellow cymbal | Y + Right bumper + D-pad up   |
| Blue cymbal   | X + Right bumper + D-pad down |
| Green cymbal  | A + Right bumper              |

Or, as flags:

| Flag        | Input             |
| :-----      | :----             |
| Red         | B                 |
| Yellow      | Y                 |
| Blue        | X                 |
| Green       | A                 |
| Pad flag    | Right stick click |
| Cymbal flag | Right bumper      |

with the yellow and blue cymbals doing d-pad up and down, respectively. Refer to the [General Notes](General%20Notes.md#deciphering-pads-and-cymbals) doc for an example of how to distinguish things.

Pedals:

| Action               | Input            |
| :-----               | :----            |
| Kick 1 (orange port) | Left bumper      |
| Kick 2 (black port)  | Left stick click |

Velocities:

- `1` = This bit is always 1 when the other bits are active.
- `0` = This bit is always 0.
- `B` = This bit is used but not constant.

  | Action | Input         | Bits                     |
  | :----- | :----         | :--:                     |
  | Red    | Left stick X  | `0b_0BBB_BBBB_BBBB_BBBB` |
  | Yellow | Left stick Y  | `0b_1BBB_BBBB_BBBB_BBBB` |
  | Blue   | Right stick X | `0b_0BBB_BBBB_BBBB_BBBB` |
  | Green  | Right stick Y | `0b_1BBB_BBBB_BBBB_BBBB` |

- The range is inverted. This is done for compatibility with Rock Band 1 kits, which don't report velocity and thus would always report 0.
    - For Red and Blue: `0x0000 (0)` for the hardest hit, and `0x7FFF (32767)` for the softest measurable hit.
    - For Yellow and Green: `0xFFFF (-1)` for the hardest hit, and `0x8000 (-32768)` for the softest measurable hit.
- The differences between the colors suggest that they just wanted to invert the Y axis which is a thing commonly done with joysticks on gamepads.
- If you hit both the pad and cymbal of the same color simultaneously, the pads velocity will be in its respective velocity byte, but the cymbals velocity will be placed into the red velocity byte.
  In this scenario you end up with a velocity in the red velocity byte but the red button bit won't be set.

### As A Struct

```cpp
struct XInputFourLaneDrumsGamepad
{
    bool dpadUp : 1;
    bool dpadDown : 1;
    bool dpadLeft : 1;
    bool dpadRight : 1;

    bool start : 1;
    bool back : 1;
    bool pedal2 : 1;
    bool padFlag : 1;

    bool pedal1 : 1;
    bool cymbalFlag : 1;
    bool guide : 1;
    bool : 1;

    bool green : 1;
    bool red : 1;
    bool blue : 1;
    bool yellow : 1;

    uint8_t unused[2];
    int16le_t redVelocity;
    int16le_t yellowVelocity;
    int16le_t blueVelocity;
    int16le_t greenVelocity;
} __attribute__((packed));
```

## References

- Observations from my own hardware
