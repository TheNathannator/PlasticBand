# PS3 Device Descriptors Template

## USB Descriptors

<details markdown="1">
<summary>TDD Output</summary>

Collected with [TDD](https://www.thesycon.de/eng/usb_descriptordumper.shtml) on Windows.

```plain
Information for device Seven45 Guitar Controller (VID=0x12BA PID=0x0200):

------------------------------
Connection Information:
------------------------------
Device current bus speed: FullSpeed
Device supports USB 1.1 specification
Device supports USB 2.0 specification
Device address: 0x0006
Current configuration value: 0x01
Number of open pipes: 2


------------------------------
Device Descriptor:
------------------------------
0x12	bLength
0x01	bDescriptorType
0x0110	bcdUSB
0x00	bDeviceClass
0x00	bDeviceSubClass
0x00	bDeviceProtocol
0x40	bMaxPacketSize0   (64 bytes)
0x12BA	idVendor
0x0200	idProduct
0x0200	bcdDevice
0x01	iManufacturer   "Licensed by Sony Computer Entertainment America"
0x02	iProduct        "Seven45 Guitar Controller"
0x00	iSerialNumber
0x01	bNumConfigurations


-------------------------
Configuration Descriptor:
-------------------------
0x09	bLength
0x02	bDescriptorType
0x0029	wTotalLength   (41 bytes)
0x01	bNumInterfaces
0x01	bConfigurationValue
0x00	iConfiguration
0x80	bmAttributes   (Bus-powered Device)
0x32	bMaxPower      (100 mA)

Interface Descriptor:
------------------------------
0x09	bLength
0x04	bDescriptorType
0x00	bInterfaceNumber
0x00	bAlternateSetting
0x02	bNumEndPoints
0x03	bInterfaceClass      (Human Interface Device Class)
0x00	bInterfaceSubClass
0x00	bInterfaceProtocol
0x00	iInterface

HID Descriptor:
------------------------------
0x09	bLength
0x21	bDescriptorType
0x0111	bcdHID
0x00	bCountryCode
0x01	bNumDescriptors
0x22	bDescriptorType   (Report descriptor)
0x0089	bDescriptorLength

Endpoint Descriptor:
------------------------------
0x07	bLength
0x05	bDescriptorType
0x02	bEndpointAddress  (OUT endpoint 2)
0x03	bmAttributes      (Transfer: Interrupt / Synch: None / Usage: Data)
0x0040	wMaxPacketSize    (1 x 64 bytes)
0x0A	bInterval         (10 frames)

Endpoint Descriptor:
------------------------------
0x07	bLength
0x05	bDescriptorType
0x81	bEndpointAddress  (IN endpoint 1)
0x03	bmAttributes      (Transfer: Interrupt / Synch: None / Usage: Data)
0x0040	wMaxPacketSize    (1 x 64 bytes)
0x04	bInterval         (4 frames)

Microsoft OS Descriptor is not available. Error code: 0x0000001F


--------------------------------
String Descriptor Table
--------------------------------
Index  LANGID  String
0x00   0x0000  0x0409
0x01   0x0409  "Licensed by Sony Computer Entertainment America"
0x02   0x0409  "Seven45 Guitar Controller"

------------------------------

Connection path for device:
USB xHCI Compliant Host Controller
Root Hub
Seven45 Guitar Controller (VID=0x12BA PID=0x0200) Port: 9

Running on: Windows 10 or greater (Build Version 26200)

Brought to you by TDD v2.19.0, Dec  5 2023, 12:08:38
```

</details>

## HID Report Descriptor

TODO

<!--
<details markdown="1">
<summary>Raw bytes</summary>

Dumped with usbhid-dump on Linux.

-OR-

Reconstructed with hidapi on Windows.

```plain
```

</details>

<details markdown="1">
<summary>Decoded</summary>

Decoded with [hidrdd](https://github.com/abend0c1/hidrdd).

```cpp
```

</details>
-->

## HID Feature Reports

### PS3 Feature Report

TODO

<!--
<details markdown="1">
<summary>Raw bytes</summary>

```plain
```

</details>

<details markdown="1">
<summary>Decoded</summary>

(Refer to the [PS3 feature report definition](../../protocols/ps3.md#feature-report) for decoding.)

- Feature usage: `0x2621`
- Protocol version: `0x01`
- Supported features: pressure? motion? LEDs? (`0x0X`)

</details>
-->
