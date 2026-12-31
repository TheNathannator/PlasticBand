# Xbox One Guitar Hero Live Guitar Descriptors

## USB Descriptors

<details markdown="1">
<summary>TDD Output</summary>

Collected with [TDD](https://www.thesycon.de/eng/usb_descriptordumper.shtml) on Windows.

```plain
Information for device Guitar Hero  (VID=0x1430 PID=0x079B):

------------------------------
Connection Information:
------------------------------
Device current bus speed: FullSpeed
Device supports USB 1.1 specification
Device supports USB 2.0 specification
Device address: 0x0002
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
0x079B	idProduct
0x0110	bcdDevice
0x01	iManufacturer   "Activision"
0x02	iProduct        "Guitar Hero "
0x03	iSerialNumber   "0000B32835495C99"
0x01	bNumConfigurations


-------------------------
Configuration Descriptor:
-------------------------
0x09	bLength
0x02	bDescriptorType
0x0020	wTotalLength   (32 bytes)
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
0x01	bEndpointAddress  (OUT endpoint 1)
0x03	bmAttributes      (Transfer: Interrupt / Synch: None / Usage: Data)
0x0040	wMaxPacketSize    (1 x 64 bytes)
0x04	bInterval         (4 frames)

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
0x01   0x0409  "Activision"
0x02   0x0409  "Guitar Hero "
0x03   0x0409  "0000B32835495C99"

------------------------------

Connection path for device:
USB xHCI Compliant Host Controller
Root Hub
Guitar Hero  (VID=0x1430 PID=0x079B) Port: 6

Running on: Windows 10 or greater (Build Version 26200)

Brought to you by TDD v2.19.0, Dec  5 2023, 12:08:38
```

</details>

## GIP Hello

<details markdown="1">
<summary>Raw bytes</summary>

```plain
xx xx xx xx xx xx xx xx 30 14 9B 07 01 00 00 00 10 01 01 00 00 01 01 00 01 00 01 00
```

</details>

<details markdown="1">
<summary>Decoded</summary>

- Vendor ID: `0x1430`
- Product ID: `0x079B`
- Firmware version: 1.0.272.1
- Hardware version: 0.1
- RF protocol version: 1.0
- Security protocol version: 1.0
- GIP version: 1.0

</details>

## GIP Metadata

<details markdown="1">
<summary>Raw bytes</summary>

```plain
10 00 01 00 00 00 00 00 00 00 00 00 00 00 25 01 CF 00 16 00 1F 00 20 00 27 00 2D 00 8E 00 00 00
00 00 00 00 00 00 02 01 00 00 00 01 00 00 00 00 06 01 02 03 04 06 07 05 01 04 05 06 0A 03 19 00
41 63 74 69 76 69 73 69 6F 6E 2E 58 62 6F 78 2E 49 6E 70 75 74 2E 47 48 37 1A 00 57 69 6E 64 6F
77 73 2E 58 62 6F 78 2E 49 6E 70 75 74 2E 47 61 6D 65 70 61 64 27 00 57 69 6E 64 6F 77 73 2E 58
62 6F 78 2E 49 6E 70 75 74 2E 4E 61 76 69 67 61 74 69 6F 6E 43 6F 6E 74 72 6F 6C 6C 65 72 04 D9
FD 12 FD 73 8E C7 47 A2 31 96 26 8C 38 00 9A 2C 40 2E 08 DF 07 E1 45 A5 AB A3 12 7A F1 97 B5 E7
1F F3 B8 86 73 E9 40 A9 F8 2F 21 26 3A CF B7 56 FF 76 97 FD 9B 81 45 AD 45 B6 45 BB A5 26 D6 03
17 00 20 0E 00 01 00 10 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 17 00 21 20 00 01 00 10 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 17 00 22 08 00 01 00 08 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00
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
      { "Major": 1, "Minor": 0 },
      { "Major": 1, "Minor": 0 }
    ],
    "SupportedAudioFormats": [],
    "SupportedInSystemCommands": [1, 2, 3, 4, 6, 7],
    "SupportedOutSystemCommands": [1, 4, 5, 6, 10],
    "PreferredTypes": [
      "Activision.Xbox.Input.GH7",
      "Windows.Xbox.Input.Gamepad",
      "Windows.Xbox.Input.NavigationController"
    ],
    "SupportedInterfaces": [
      "fd12fdd9-8e73-47c7-a231-96268c38009a",
      "082e402c-07df-45e1-a5ab-a3127af197b5", // Microsoft.Xbox.Input.IGamepad
      "b8f31fe7-7386-40e9-a9f8-2f21263acfb7", // Windows.Xbox.Input.INavigationController
      "9776ff56-9bfd-4581-ad45-b645bba526d6"  // Windows.Xbox.Input.IController
    ]
  },
  "Messages": [
    {
      "MessageType": 32,
      "MessageLength": 14,
      "DataType": "Custom",
      "IsDownstream": true,
      "Period": 0,
      "PersistenceTimeout": 0
    },
    {
      "MessageType": 33,
      "MessageLength": 32,
      "DataType": "Custom",
      "IsDownstream": true,
      "Period": 0,
      "PersistenceTimeout": 0
    },
    {
      "MessageType": 34,
      "MessageLength": 8,
      "DataType": "Custom",
      "IsUpstream": true,
      "Period": 0,
      "PersistenceTimeout": 0
    }
  ]
}
```

</details>
