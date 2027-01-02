# PS3 Guitar Hero Guitars

## Device Info

- Vendor/product ID:
    - PS3 guitars: `12BA:0100`
    - World Tour PC guitar: `1430:474C`
- Revision:
    - Les Paul: `0x0108`
    - World Tour (PS3): `0x0108`
    - World Tour (PC):
    - GH5: `0x0005`
    - WoR: `0x0108`
- Manufacturer string:
    - Les Paul: `Licensed by Sony Computer Entertainment`
    - World Tour (PS3): `Licensed by Sony Computer Entertainment`
    - World Tour (PC):
    - GH5: `Licensed by Sony Computer Entertainment`
    - WoR: `GuitarHero for Playstation (R) 3`
- Device name:
    - Les Paul: `Guitar Hero3 for PlayStation (R) 3`
    - World Tour (PS3): `Guitar Hero4 for PlayStation (R) 3`
    - World Tour (PC): `Guitar Hero for PC/MAC`
    - GH5: `Guitar Hero5 for PlayStation (R) 3`
    - WoR: `GuitarHero for Playstation (R) 3`
- PS3 flags: `supportsMotionSensors`, `supportsLed` (`0x06`)

## Input Info

This device sends a report modelled after the one [documented here](../../../Base%20Reports/PS3.md). Refer to that document for the base layout.

Start/select, PS button, and d-pad work as normal, with the exception that the d-pad is neutral at 31 (`0x1F`) instead of 8.

Frets:

| Fret   | Button |
| :--:   | :----: |
| Green  | ×      |
| Red    | ○      |
| Yellow | □      |
| Blue   | Δ      |
| Orange | L1     |

Strumbar: D-pad up/down

- Note again that the PoV hat byte is neutral at 31 (`0x1F`) instead of 8 on GH guitars.

Whammy: Right stick X

- Ranges from `0x7F`/`0x80` when not pressed to `0xFF` when fully pressed.

Accelerometers:

- These guitars feature a full 3-axis accelerometer which outputs values relative to gravity. The axis names used here match the fields that they're placed on compared to the normal PS3 controller report.
- X axis (used for standard tilt): Accelerometer X
    - Below `0x200` when the guitar is pointed up, above when the guitar is pointed down.
- Y axis: Accelerometer Y
    - Above `0x200` when the guitar is face down, below when the guitar is face up.
- Z axis: Accelerometer Z
    - Above `0x200` when the guitar is pointed right, below when the guitar is pointed left.
- Values and ranges may vary. All values listed are nominal, for proper handling calibration will need to be provided.
- X, Y and Z are limited to a range of `0x180`-`0x280`

Some LP accelerometer quirks:

- When reaching its minimum, X will snap to the minimum.
- When reaching its maximum, X will snap to the maximum.

Some World Tour accelerometer quirks:

- When reaching its minimum, X will snap to the minimum. After a certain point beyond that, it will somewhat jitter between max and min.

Some WoR specific quirks:

- Z axis is always 512
- Y axis is just X + 128 if X < 512, otherwise its X - 128

Some GH5 specific quirks:

- Z axis is always 512
- Y axis is normally 384, but if the guitar is pointed directly up or down it jumps to 512
Touch/slider bar: Right stick Y

- See the [General Notes](General%20Notes.md) document for more info.

RJ14 (pedal) port: R1

Pressure axes:

- Some inputs trigger the pressure axes along with their regular inputs. Details can be found in the struct below.
- These axes are just 0 or 255, so they might as well not exist when you can just use the button fields.
- Some of these axes are triggered by two buttons. With these inputs, pressing both of the buttons will set it to 0 instead of leaving it at 255.

### As A Struct

```cpp
struct PS3GuitarHeroGuitarState
{
#ifdef WINDOWS
    uint8_t reportId = 0x00;
#endif

    bool yellow : 1; // square
    bool green : 1; // cross
    bool red : 1; // circle
    bool blue : 1; // triangle

    bool orange : 1; // l1
    bool spPedal : 1; // r1
    bool : 1;
    bool : 1;

    bool select : 1;
    bool start : 1;
    bool : 1;
    bool : 1;

    bool ps : 1;
    uint8_t : 3;

    //      0
    //   7     1
    // 6    31   2
    //   5     3
    //      4
    uint8_t dpad_strum;

    uint8_t unused_leftStick[2];
    uint8_t whammy; // rightStickX
    uint8_t slider; // rightStickY

    // The pressure values here are mapped a little nonsensically compared to the base PS3 report
    uint8_t pressure_dpadRight_yellow; // pressure[0]
    uint8_t pressure_dpadLeft; // pressure[1]
    uint8_t pressure_dpadUp_green; // pressure[2]
    uint8_t pressure_dpadDown_orange; // pressure[3]
    uint8_t pressure_blue; // pressure[4]
    uint8_t pressure_red; // pressure[5]
    uint8_t unused_pressure[6]; // pressure[6-11]

    // Reminder that these values are 10-bit in range
    uint16le_t tilt_accelX;
    uint16le_t accelY;
    uint16le_t accelZ;
    uint16le_t angularRate; // unused
} __attribute__((packed));
```

## References

- https://sanjay900.github.io/guitar-configurator/controller-reverse-engineering/ps3-gh-guitar.html
- [Phase Shift mappings file](../../Other/device_list.json)
