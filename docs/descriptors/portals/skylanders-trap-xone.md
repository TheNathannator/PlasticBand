# Skylanders Traptanium Portal (Xbox One)

## USB Descriptors

<details markdown="1">
<summary>TDD Output</summary>

Collected with [TDD](https://www.thesycon.de/eng/usb_descriptordumper.shtml) on Windows.

```plain
Information for device AUDIOPORTAL (VID=0x1430 PID=0x09AA):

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
0x0200	bcdUSB
0xFF	bDeviceClass      (Vendor specific)
0xFF	bDeviceSubClass
0xFF	bDeviceProtocol
0x40	bMaxPacketSize0   (64 bytes)
0x1430	idVendor
0x09AA	idProduct
0x0227	bcdDevice
0x01	iManufacturer   "Activision"
0x02	iProduct        "AUDIOPORTAL"
0x03	iSerialNumber   "0000A02C14149883"
0x01	bNumConfigurations


-------------------------
Configuration Descriptor:
-------------------------
0x09	bLength
0x02	bDescriptorType
0x0040	wTotalLength   (64 bytes)
0x02	bNumInterfaces
0x01	bConfigurationValue
0x00	iConfiguration
0x80	bmAttributes   (Bus-powered Device)
0xFA	bMaxPower      (500 mA)

Interface Descriptor:
------------------------------
0x09	bLength
0x04	bDescriptorType
0x00	bInterfaceNumber
0x00	bAlternateSetting
0x02	bNumEndPoints
0xFF	bInterfaceClass      (Vendor specific)
0x47	bInterfaceSubClass
0xD0	bInterfaceProtocol
0x00	iInterface

Endpoint Descriptor:
------------------------------
0x07	bLength
0x05	bDescriptorType
0x81	bEndpointAddress  (IN endpoint 1)
0x03	bmAttributes      (Transfer: Interrupt / Synch: None / Usage: Data)
0x0040	wMaxPacketSize    (1 x 64 bytes)
0x04	bInterval         (4 frames)

Endpoint Descriptor:
------------------------------
0x07	bLength
0x05	bDescriptorType
0x02	bEndpointAddress  (OUT endpoint 2)
0x03	bmAttributes      (Transfer: Interrupt / Synch: None / Usage: Data)
0x0040	wMaxPacketSize    (1 x 64 bytes)
0x04	bInterval         (4 frames)

Interface Descriptor:
------------------------------
0x09	bLength
0x04	bDescriptorType
0x01	bInterfaceNumber
0x00	bAlternateSetting
0x00	bNumEndPoints
0xFF	bInterfaceClass      (Vendor specific)
0x47	bInterfaceSubClass
0xD0	bInterfaceProtocol
0x00	iInterface

Interface Descriptor:
------------------------------
0x09	bLength
0x04	bDescriptorType
0x01	bInterfaceNumber
0x01	bAlternateSetting
0x02	bNumEndPoints
0xFF	bInterfaceClass      (Vendor specific)
0x47	bInterfaceSubClass
0xD0	bInterfaceProtocol
0x00	iInterface

Endpoint Descriptor:
------------------------------
0x07	bLength
0x05	bDescriptorType
0x03	bEndpointAddress  (OUT endpoint 3)
0x01	bmAttributes      (Transfer: Isochronous / Synch: None / Usage: Data)
0x0040	wMaxPacketSize    (1 x 64 bytes)
0x01	bInterval         (1 frames)

Endpoint Descriptor:
------------------------------
0x07	bLength
0x05	bDescriptorType
0x84	bEndpointAddress  (IN endpoint 4)
0x01	bmAttributes      (Transfer: Isochronous / Synch: None / Usage: Data)
0x0040	wMaxPacketSize    (1 x 64 bytes)
0x01	bInterval         (1 frames)

Microsoft OS Descriptor is not available. Error code: 0x0000001F


--------------------------------
String Descriptor Table
--------------------------------
Index  LANGID  String
0x00   0x0000  0x0409
0x01   0x0409  "Activision"
0x02   0x0409  "AUDIOPORTAL"
0x03   0x0409  "0000A02C14149883"

------------------------------

Connection path for device:
USB xHCI Compliant Host Controller
Root Hub
AUDIOPORTAL (VID=0x1430 PID=0x09AA) Port: 3

Running on: Windows 10 or greater (Build Version 19045)

Brought to you by TDD v2.17.0, Feb 23 2021, 14:04:02
```

</details>

## GIP Hello

<details markdown="1">
<summary>Raw bytes</summary>

```plain
xx xx xx xx xx xx xx xx 30 14 AB 09 01 00 00 00 32 02 01 00 00 01 01 00 01 00 01 00
```

</details>

<details markdown="1">
<summary>Decoded</summary>

- Vendor ID: `0x1430`
- Product ID: `0x09AB` (differs from the one reported over USB)
- Firmware version: 1.0.562.1
- Hardware version: 0.1
- RF protocol version: 1.0
- Security protocol version: 1.0
- GIP version: 1.0

</details>

## GIP Metadata

<details markdown="1">
<summary>Raw bytes</summary>

```plain
10 00 01 00 00 00 00 00 00 00 00 00 00 00 8E 00 66 00 16 00 1B 00 1C 00 23 00 29 00 45 00 00 00
00 00 00 00 00 00 01 01 00 00 00 00 06 01 02 03 04 06 1F 05 01 04 05 06 1F 01 00 44 69 73 6E 65
79 2E 58 62 6F 78 2E 49 6E 66 69 6E 69 74 79 2E 42 61 73 65 02 3C 17 0D E9 9B 30 A6 41 A4 77 82
6E 2C 97 D8 82 56 FF 76 97 FD 9B 81 45 AD 45 B6 45 BB A5 D6 01 17 00 21 20 00 01 00 18 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00
```

</details>

<details markdown="1">
<summary>Decoded</summary>

Decoded using the [gip-metadata-compiler](https://github.com/TheNathannator/PlasticBand/tree/main/tools/crates/gip-metadata-compiler) tool.

```json
{
  "MetadataHeader": {
    "MajorVersion": 1,
    "MinorVersion": 0
  },
  "DeviceMetadata": {
    "SupportedDeviceFirmwareVersions": [
      {
        "Major": 1,
        "Minor": 0
      }
    ],
    "SupportedAudioFormats": [],
    "SupportedInSystemCommands": [
      1,
      2,
      3,
      4,
      6,
      31
    ],
    "SupportedOutSystemCommands": [
      1,
      4,
      5,
      6,
      31
    ],
    "PreferredTypes": [
      "Activision.Xbox.Skylanders.Portal"
    ],
    "SupportedInterfaces": [
      "7788a200-601f-40b8-9b36-26ec56c7c452",
      "9776ff56-9bfd-4581-ad45-b645bba526d6" // Windows.Xbox.Input.IController
    ]
  },
  "Messages": [
    {
      "MessageType": 33,
      "MessageLength": 30,
      "DataType": "Custom",
      "IsUpstream": true,
      "IsDownstream": true,
      "Period": 0,
      "PersistenceTimeout": 0
    }
  ]
}
```

</details>
