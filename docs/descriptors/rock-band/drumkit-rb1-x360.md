# Mad Catz Rock Band 1 Wired Drumkit (Xbox 360)

## USB Descriptors

<details markdown="1">
<summary>TDD Output</summary>

Collected with [TDD](https://www.thesycon.de/eng/usb_descriptordumper.shtml) on Windows.

```plain
Information for device Harmonix Drum Kit for Xbox 360 (VID=0x1BAD PID=0x0003):

------------------------------
Connection Information:
------------------------------
Device current bus speed: FullSpeed
Device supports USB 1.1 specification
Device supports USB 2.0 specification
Device address: 0x0028
Current configuration value: 0x01
Number of open pipes: 7


------------------------------
Device Descriptor:
------------------------------
0x12	bLength
0x01	bDescriptorType
0x0200	bcdUSB
0xFF	bDeviceClass      (Vendor specific)
0xFF	bDeviceSubClass
0xFF	bDeviceProtocol
0x08	bMaxPacketSize0   (8 bytes)
0x1BAD	idVendor
0x0003	idProduct
0x0102	bcdDevice
0x01	iManufacturer   "Harmonix Music"
0x02	iProduct        "Harmonix Drum Kit for Xbox 360"
0x03	iSerialNumber   "0029222B"
0x01	bNumConfigurations


-------------------------
Configuration Descriptor:
-------------------------
0x09	bLength
0x02	bDescriptorType
0x0099	wTotalLength   (153 bytes)
0x04	bNumInterfaces
0x01	bConfigurationValue
0x00	iConfiguration
0xA0	bmAttributes   (Bus-powered Device, Remote-Wakeup)
0xFA	bMaxPower      (500 mA)

Interface Descriptor:
------------------------------
0x09	bLength
0x04	bDescriptorType
0x00	bInterfaceNumber
0x00	bAlternateSetting
0x02	bNumEndPoints
0xFF	bInterfaceClass      (Vendor specific)
0x5D	bInterfaceSubClass
0x01	bInterfaceProtocol
0x00	iInterface

Unknown Descriptor:
------------------------------
0x11	bLength
0x21	bDescriptorType
Hex dump:
0x11 0x21 0x10 0x01 0x08 0x25 0x81 0x14 0x03 0x03
0x03 0x04 0x13 0x02 0x08 0x03 0x03

Endpoint Descriptor:
------------------------------
0x07	bLength
0x05	bDescriptorType
0x81	bEndpointAddress  (IN endpoint 1)
0x03	bmAttributes      (Transfer: Interrupt / Synch: None / Usage: Data)
0x0020	wMaxPacketSize    (1 x 32 bytes)
0x04	bInterval         (4 frames)

Endpoint Descriptor:
------------------------------
0x07	bLength
0x05	bDescriptorType
0x02	bEndpointAddress  (OUT endpoint 2)
0x03	bmAttributes      (Transfer: Interrupt / Synch: None / Usage: Data)
0x0020	wMaxPacketSize    (1 x 32 bytes)
0x08	bInterval         (8 frames)

Interface Descriptor:
------------------------------
0x09	bLength
0x04	bDescriptorType
0x01	bInterfaceNumber
0x00	bAlternateSetting
0x04	bNumEndPoints
0xFF	bInterfaceClass      (Vendor specific)
0x5D	bInterfaceSubClass
0x03	bInterfaceProtocol
0x00	iInterface

Unknown Descriptor:
------------------------------
0x1B	bLength
0x21	bDescriptorType
Hex dump:
0x1B 0x21 0x00 0x01 0x01 0x01 0x83 0x40 0x01 0x04
0x20 0x16 0x85 0x00 0x00 0x00 0x00 0x00 0x00 0x16
0x05 0x00 0x00 0x00 0x00 0x00 0x00

Endpoint Descriptor:
------------------------------
0x07	bLength
0x05	bDescriptorType
0x83	bEndpointAddress  (IN endpoint 3)
0x03	bmAttributes      (Transfer: Interrupt / Synch: None / Usage: Data)
0x0020	wMaxPacketSize    (1 x 32 bytes)
0x02	bInterval         (2 frames)

Endpoint Descriptor:
------------------------------
0x07	bLength
0x05	bDescriptorType
0x04	bEndpointAddress  (OUT endpoint 4)
0x03	bmAttributes      (Transfer: Interrupt / Synch: None / Usage: Data)
0x0020	wMaxPacketSize    (1 x 32 bytes)
0x04	bInterval         (4 frames)

Endpoint Descriptor:
------------------------------
0x07	bLength
0x05	bDescriptorType
0x85	bEndpointAddress  (IN endpoint 5)
0x03	bmAttributes      (Transfer: Interrupt / Synch: None / Usage: Data)
0x0020	wMaxPacketSize    (1 x 32 bytes)
0x40	bInterval         (64 frames)

Endpoint Descriptor:
------------------------------
0x07	bLength
0x05	bDescriptorType
0x05	bEndpointAddress  (OUT endpoint 5)
0x03	bmAttributes      (Transfer: Interrupt / Synch: None / Usage: Data)
0x0020	wMaxPacketSize    (1 x 32 bytes)
0x10	bInterval         (16 frames)

Interface Descriptor:
------------------------------
0x09	bLength
0x04	bDescriptorType
0x02	bInterfaceNumber
0x00	bAlternateSetting
0x01	bNumEndPoints
0xFF	bInterfaceClass      (Vendor specific)
0x5D	bInterfaceSubClass
0x02	bInterfaceProtocol
0x00	iInterface

Unknown Descriptor:
------------------------------
0x09	bLength
0x21	bDescriptorType
Hex dump:
0x09 0x21 0x00 0x01 0x01 0x22 0x86 0x07 0x00

Endpoint Descriptor:
------------------------------
0x07	bLength
0x05	bDescriptorType
0x86	bEndpointAddress  (IN endpoint 6)
0x03	bmAttributes      (Transfer: Interrupt / Synch: None / Usage: Data)
0x0020	wMaxPacketSize    (1 x 32 bytes)
0x10	bInterval         (16 frames)

Interface Descriptor:
------------------------------
0x09	bLength
0x04	bDescriptorType
0x03	bInterfaceNumber
0x00	bAlternateSetting
0x00	bNumEndPoints
0xFF	bInterfaceClass      (Vendor specific)
0xFD	bInterfaceSubClass
0x13	bInterfaceProtocol
0x04	iInterface   "Xbox Security Method 3, Version 1.00, © 2005 Microsoft Corporation. All rights reserved."

Unknown Descriptor:
------------------------------
0x06	bLength
0x41	bDescriptorType
Hex dump:
0x06 0x41 0x00 0x01 0x01 0x03

Microsoft OS Descriptor:
------------------------------
0x12	bLength
0x03	bDescriptorType
Hex dump:
0x12 0x03 0x4D 0x00 0x53 0x00 0x46 0x00 0x54 0x00
0x31 0x00 0x30 0x00 0x30 0x00 0x90 0x00


--------------------------------
String Descriptor Table
--------------------------------
Index  LANGID  String
0x00   0x0000  0x0409
0x01   0x0409  "Harmonix Music"
0x02   0x0409  "Harmonix Drum Kit for Xbox 360"
0x03   0x0409  "0029222B"
0x04   0x0409  "Xbox Security Method 3, Version 1.00, © 2005 Microsoft Corporation. All rights reserved."

------------------------------

Connection path for device:
USB xHCI Compliant Host Controller
Root Hub
Generic USB Hub
Harmonix Drum Kit for Xbox 360 (VID=0x1BAD PID=0x0003) Port: 3

Running on: Windows 10 or greater (Build Version 22631)

Brought to you by TDD v2.19.0, Dec  5 2023, 12:08:38
```

</details>

## XUSB Capabilities

<details markdown="1">
<summary>From XUSB Driver</summary>

Retrieved from the XUSB driver via [SharpXusb](https://github.com/TheNathannator/SharpXusb)'s test app.

```plain
Type:         0x01 (Gamepad)
SubType:      0x08 (DrumKit)
Flags:        0x000C (Voice, PluginModules)
VendorId:     0x1BAD
ProductId:    0x0003
Revision:     0x0102
Buttons:      0xF53F
Triggers:     L: 0x00  R: 0x00
LeftThumb:    X: 0x0000  Y: 0x0000
RightThumb:   X: 0x0000  Y: 0x0000
Ext:          0x00-00-00-00-00-00
LeftMotorSpeed:   0x00
RightMotorSpeed:  0x00
```

</details>
