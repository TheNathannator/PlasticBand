# Microsoft Wireless Racing Wheel (Xbox 360)

## XUSB Capabilities

<details markdown="1">
<summary>From XUSB Driver</summary>

Retrieved from the XUSB driver via [SharpXusb](https://github.com/TheNathannator/SharpXusb)'s test app.

```plain
Type:         0x01 (Gamepad)
SubType:      0x02 (Wheel)
Flags:        0x0007 (ForceFeedback, Wireless, Voice)
VendorId:     0x045E
ProductId:    0x0000
Revision:     0x0016
Buttons:      0xFF3F
Triggers:     L: 0xFF  R: 0xFF
LeftThumb:    X: 0xFFFF  Y: 0x0000
RightThumb:   X: 0x0000  Y: 0x0000
Ext:          0x00-00-00-00-00-00
LeftMotorSpeed:   0xFF
RightMotorSpeed:  0xFF
```

</details>

Miscellaneous note: the XUSB driver on Windows assigns the virtual HID device a product id of `0x02a1`.
