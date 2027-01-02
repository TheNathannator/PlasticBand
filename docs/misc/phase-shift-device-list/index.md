# Phase Shift Device List

[Phase Shift](https://dwsk.televerse.co.uk/index_phase_shift.html) is a Rock Band clone from circa 2010. As of its most recent freeware release, it contains a large collection of community-sourced mappings for various instrument controllers in a configuration file. Not many of them are useful towards this project, but they are preserved here for posterity nonetheless.

Due to the size of this file, it is not displayed on this page directly.

- [Original file](device_list.ini)
- [JSON conversion](device_list.json) ([converter](https://github.com/TheNathannator/Phase-Shift-Device-List-Converter))

---

## File Format

Phase Shift uses both XInput and DirectInput for reading input devices. The mappings in this file are for DirectInput devices only.

This file is XML-like, with one top-level `<DEVICE>` node for every set of device mappings.

```xml
<DEVICE>
    ...
</DEVICE>
<DEVICE>
    ...
</DEVICE>
<DEVICE>
    ...
</DEVICE>
```

Properties for matching against and mapping devices are contained within:

TODO MkDocs is messing up bullet point nesting

- `<NAME>`: The device name as reported by DirectInput.
- `<FNAME>`: A friendly name for this device.
- `<TYPE>`: The type of controller to map this device as:
    - `0`: Drumkit
    - `1`: Guitar
    - `2`: Gamepad
- `<METHOD>`: Unknown; only used value is simply `1`.
- `<VID>`: The device's vendor ID, as a base 10 integer.
- `<PID>`: The device's product ID, as a base 10 integer.
- `<MAGICBUTTON>`: Bitmask of buttons that are constantly held. `-1` if none.
- `<MAGICDATA>`: Any PoV hat direction that is constantly held. `-1` if none.
- `<XROTCEN>`: The center of the X tilt axis.
- `<GYROCUTOFF>`: Unsure; probably a deadzone for tilt values?
- `<BUTTONS>`: The input mappings for this device.
    - Mappings are keyed by node name, and the values of these nodes is formatted as `byteOffset,max,min` (e.g. `54,128,0`).
    - `byteOffset` is the byte offset into the `DIJOYSTATE/DIJOYSTATE2` structure.
        - Byte offsets 0-31 and >=176 are 4-byte integer axes.
        - Byte offsets 32-47 are 4-byte PoV hats.
        - Byte offsets 48-176 are 1-byte buttons (released = 0, pressed = 255).
    - For buttons, `min` is `0` and `max` is `128`.
    - For axes, `min` and `max` are the min/max of the axis range.
    - For hats, `min` is the resting point of the hat, and `max` is the PoV position this mapping targets.

```xml
<DEVICE>
    <NAME>Controller (Xbox 360 Wireless Receiver for Windows)</NAME>
    <FNAME>Xbox 360 Wireless Generic Guitar (O)</FNAME>
    <VID>1118</VID>
    <PID>1817</PID>
    <MAGICBUTTON>-1</MAGICBUTTON>
    <MAGICDATA>-1</MAGICDATA>
    <XROTCEN>0</XROTCEN>
    <GYROCUTOFF>99</GYROCUTOFF>
    <TYPE>1</TYPE>
    <BUTTONS>
        ...
    </BUTTONS>
</DEVICE>
```

Available mappings under `<BUTTONS>`:

- `<GREEN>`: Green fret/drum.
- `<RED>`: Red fret/drum.
- `<YELLOW>`: Yellow fret/drum.
- `<BLUE>`: Blue fret/drum.
- `<ORANGE>`: Orange fret/drum.
- `<UP>`: D-pad up.
- `<DOWN>`: D-pad down.
- `<LEFT>`: D-pad left.
- `<RIGHT>`: D-pad right.
- `<BACK>`: Menu back/select.
- `<START>`: Menu start.
- `<STRUMUP>`: Strum up.
- `<STRUMDOWN>`: Strum down.
- `<BASS>`: Kick pedal 1.
- `<BASS2>`: Kick pedal 2.
- `<CYMBAL>`: RB drumkit cymbal modifier.
- `<TOM>`: RB drumkit drum modifier.
- `<XGYRO>`: X tilt axis/button.
- `<YGYRO>`: Y tilt axis/button.
- `<WHAMMY>`: Whammy axis.
- `<SLIDER>`: GH touch bar axis.

Complete example for one device entry:

```xml
<DEVICE>
    <NAME>Controller (Xbox 360 Wireless Receiver for Windows)</NAME>
    <FNAME>Xbox 360 Wireless Generic Guitar (O)</FNAME>
    <VID>1118</VID>
    <PID>1817</PID>
    <MAGICBUTTON>-1</MAGICBUTTON>
    <MAGICDATA>-1</MAGICDATA>
    <XROTCEN>0</XROTCEN>
    <GYROCUTOFF>99</GYROCUTOFF>
    <TYPE>1</TYPE>
    <BUTTONS>
        <GREEN>48,128,0</GREEN>
        <RED>49,128,0</RED>
        <YELLOW>51,128,0</YELLOW>
        <BLUE>50,128,0</BLUE>
        <ORANGE>52,128,0</ORANGE>
        <UP>32,0,4294967295</UP>
        <DOWN>32,18000,4294967295</DOWN>
        <LEFT>32,27000,4294967295</LEFT>
        <RIGHT>32,9000,4294967295</RIGHT>
        <BACK>54,128,0</BACK>
        <START>55,128,0</START>
        <STRUMUP>32,0,4294967295</STRUMUP>
        <STRUMDOWN>32,18000,4294967295</STRUMDOWN>
        <WHAMMY>12,65535,0</WHAMMY>
        <SLIDER>0,65535,0</SLIDER>
        <XGYRO>8,65535,0</XGYRO>
        <YGYRO>16,0,65535</YGYRO>
    </BUTTONS>
</DEVICE>
```
