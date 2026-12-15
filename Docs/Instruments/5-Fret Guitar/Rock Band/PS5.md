# PS5 Rock Band Guitars

## Device Info

- Vendor/product ID:
  - Riffmaster, PS5 mode (PDP): `0E6F:0249`
  - Gibson SG, PS5 mode wired (CRKD): `3651:1600`
  - Gibson SG, PS5 mode dongle (CRKD): `3651:5600`
- Revision:
  - Riffmaster: `0x0101`
  - Gibson SG, PS5 mode wired (CRKD): `0x0100`
  - Gibson SG, PS5 mode dongle (CRKD):
- Device name:
  - Riffmaster: `PDP RiffMaster Guitar for PS5`
  - Gibson SG, PS5 mode wired (CRKD): `CRKD Guitar for PS5`
  - Gibson SG, PS5 mode dongle (CRKD):

## Input Info

This input report deviates from other PlayStation devices and uses the PS5 DualSense output report. For simplicity, the report will be documented similarly to how Xbox One reports are documented.

Length: 64 bytes

- Byte 0: Report ID (`0x01`)
- Byte 1: Joystick X
  - Left is `0x00`, right is `0xFF`.
- Byte 2: Joystick Y
  - Up is `0x00`, down is `0xFF`.
- Bytes 3-4: Right Joystick X/Y (CRKD only; unused `0x80` on Riffmaster)
  - Uses the DualSense right-stick axes (`0x00`..`0xFF`, centered at `0x80`; top-left oriented).
- Bytes 5-7: Unused (`0x00`)
- Byte 8-10: Buttons/d-pad
  - Byte 8, bits 0-3 (`0x0F`): D-pad
    - Same format as usual for PS3/4 stuff. This value is not a bitmask, rather it encodes different possible states as individual numbers.\
      Visual representation:

      ```
           0
        7     1
      6    15   2
        5     3
           4
      ```

      Note that the d-pad is neutral at 15 (`0x0F`) instead of 8.
  - Byte 8, bit 4 (`0x10`): Blue fret flag (□ button)
  - Byte 8, bit 5 (`0x20`): Green fret flag (× button)
  - Byte 8, bit 6 (`0x40`): Red fret flag (○ button)
  - Byte 8, bit 7 (`0x80`): Yellow fret flag (Δ button)
  - Byte 9, bit 0 (`0x01`): Orange fret flag (L1 button)
  - Byte 9, bit 1 (`0x02`): Unused (R1 button)
  - Byte 9, bit 2 (`0x04`): Unused (L2 button)
  - Byte 9, bit 3 (`0x08`): Unused (R2 button)
  - Byte 9, bit 4 (`0x10`): Select (Share / `\|/`) button
  - Byte 9, bit 5 (`0x20`): Start (Options / `≡`) button
  - Byte 9, bit 6 (`0x40`): Solo fret flag / Joystick click (L3 button)
  - Byte 9, bit 7 (`0x80`): Riffmaster P1 button default / CRKD right joystick click (R3 button)
    - Note that on the Riffmaster, the P1 button is programmable and can be remapped to any other input on the guitar.
    - On CRKD guitars, this is the second joystick's click and is independent of the solo fret flag (L3).
  - Byte 10, bit 0 (`0x01`): PlayStation button
  - Byte 10, bit 1 (`0x02`): CRKD P1 button default (touchpad press)
    - On CRKD guitars, pressing this button also updates the DualSense finger-0 touch contact at byte 32.
- Byte 11: Unused (`0x00`)
- Bytes 12-15: Packet counter (little-endian)
- Bytes 16-29: Unused (`0x00`)
- Byte 30: Battery status and level
  - Upper nibble (`>> 4`): charging status (`0x0` = discharging, `0x1` = charging, `0x2` = full)
  - Lower nibble (`& 0x0F`): battery level (percentage approximated as `min(level * 10 + 5, 100)` when discharging/charging)
  - On CRKD wired guitars, this reports constant `0x1B` (charging / 100%).
- Byte 31: Unused (`0x00`)
- Bytes 32-36: DualSense touchpad finger-0 data (CRKD)
  - Byte 32: Finger-0 contact byte — bit 7 (`0x80`) is `1` when released and `0` when pressed; bits 0-6 are a 7-bit touch ID that increments on each press of the touchpad / CRKD P1 button (`Byte 10 bit 1`).
  - Bytes 33-36: Static coordinates (`9F 33 21 80` on CRKD wired).
- Bytes 37-40: Unused (`0x00`)
- Byte 41: Whammy
  - Ranges from `0x00` when not pressed to `0xFF` when fully pressed.
- Byte 42: Tilt
  - Nominally, `0x00` when parallel, `0xFF` when straight up.
  - On CRKD guitars (wired), tilt is digital (`0x00` or `0xFF`) and simultaneously asserts D-pad Left (`0x06`) in byte 8 while active.
- Byte 43: Upper fret bitmask
  - Bit 0 (`0x01`) - Green
  - Bit 1 (`0x02`) - Red
  - Bit 2 (`0x04`) - Yellow
  - Bit 3 (`0x08`) - Blue
  - Bit 4 (`0x10`) - Orange
- Byte 44: Lower (solo) fret bitmask
  - Bit 0 (`0x01`) - Green
  - Bit 1 (`0x02`) - Red
  - Bit 2 (`0x04`) - Yellow
  - Bit 3 (`0x08`) - Blue
  - Bit 4 (`0x10`) - Orange
- Bytes 45-55: Unused (`0x00`)
- Bytes 56-63: Checksum
  - Unsure how this checksum is implemented; for general purposes it likely doesn't matter.

### As A Struct

```cpp
struct PS5RockBandGuitarState
{
    uint8_t reportId = 0x01;

    uint8_t joystickX;
    uint8_t joystickY;
#ifdef CRKD
    uint8_t rightJoystickX;
    uint8_t rightJoystickY;
    uint8_t unused1[3];
#else
    uint8_t unused1[5];
#endif

    //      0
    //    7   1
    //  6  15   2
    //    5   3
    //      4
    uint8_t dpad_strum : 4;
    bool blueFlag : 1;
    bool greenFlag : 1;
    bool redFlag : 1;
    bool yellowFlag : 1;

    bool orangeFlag : 1;
    uint8_t : 3;
    bool share : 1;
    bool options : 1;
    bool soloFlag : 1;
#ifdef CRKD
    bool rightJoystickClick : 1;
#else
    bool p1 : 1;
#endif

    bool ps : 1;
    bool touchpad : 1; // CRKD P1 default
    uint8_t : 6;

    uint8_t unused2;

    uint32le_t packetCounter;

    uint8_t unused3[14];
    uint8_t batteryLevel : 4;
    uint8_t batteryStatus : 4;
    uint8_t unused4;
    uint8_t touchContact;
    uint8_t unused5[8];

    uint8_t whammy;
    uint8_t tilt;

    bool green : 1;
    bool red : 1;
    bool yellow : 1;
    bool blue : 1;
    bool orange : 1;
    uint8_t : 3;

    bool soloGreen : 1;
    bool soloRed : 1;
    bool soloYellow : 1;
    bool soloBlue : 1;
    bool soloOrange : 1;
    uint8_t : 3;

    uint8_t unused6[11];
    uint64le_t checksum;

    bool joystickClick() { return soloFlag && !(soloGreen | soloRed | soloYellow | soloBlue | soloOrange); }
} __attribute__((packed));
```
