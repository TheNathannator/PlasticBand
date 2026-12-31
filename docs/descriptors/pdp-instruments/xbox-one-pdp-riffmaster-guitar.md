# Xbox One PDP Riffmaster Guitar Descriptors

## USB Descriptors

<details markdown="1">
<summary>TDD Output</summary>

Collected with [TDD](https://www.thesycon.de/eng/usb_descriptordumper.shtml) on Windows.

```plain
Information for device PDP RiffMaster Guitar for Xbox (VID=0x0E6F PID=0x0248):

------------------------------
Connection Information:
------------------------------
Device current bus speed: FullSpeed
Device supports USB 1.1 specification
Device supports USB 2.0 specification
Device address: 0x0005
Current configuration value: 0x01
Number of open pipes: 2


------------------------------
Device Descriptor:
------------------------------
0x12	bLength
0x01	bDescriptorType
0x0200	bcdUSB
0xFF	bDeviceClass      (Vendor specific)
0x47	bDeviceSubClass
0xD0	bDeviceProtocol
0x40	bMaxPacketSize0   (64 bytes)
0x0E6F	idVendor
0x0248	idProduct
0x0101	bcdDevice
0x01	iManufacturer   "Performance Designed Products"
0x02	iProduct        "PDP RiffMaster Guitar for Xbox"
0x03	iSerialNumber   (omitted)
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
0x00DC	wMaxPacketSize    (1 x 220 bytes)
0x01	bInterval         (1 frames)

Endpoint Descriptor:
------------------------------
0x07	bLength
0x05	bDescriptorType
0x83	bEndpointAddress  (IN endpoint 3)
0x01	bmAttributes      (Transfer: Isochronous / Synch: None / Usage: Data)
0x006E	wMaxPacketSize    (1 x 110 bytes)
0x01	bInterval         (1 frames)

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
0x01   0x0409  "Performance Designed Products"
0x02   0x0409  "PDP RiffMaster Guitar for Xbox"
0x03   0x0409  (omitted)

------------------------------

Connection path for device:
USB xHCI Compliant Host Controller
Root Hub
Generic USB Hub
PDP RiffMaster Guitar for Xbox (VID=0x0E6F PID=0x0248) Port: 1

Running on: Windows 10 or greater (Build Version 19045)

Brought to you by TDD v2.17.0, Feb 23 2021, 14:04:02
```

</details>

## GIP Hello

<details markdown="1">
<summary>Raw bytes</summary>

```plain
xx xx xx xx xx xx xx xx 6F 0E 48 02 01 00 00 00 01 00 01 00 01 00 01 00 01 00 01 00
```

</details>

<details markdown="1">
<summary>Decoded</summary>

- Vendor ID: `0x0E6F`
- Product ID: `0x0248`
- Firmware version: 1.0.1.1
- Hardware version: 1.0
- RF protocol version: 1.0
- Security protocol version: 1.0
- GIP version: 1.0

</details>

## GIP Metadata

<details markdown="1">
<summary>Raw bytes</summary>

```plain
10 00 01 00 00 00 00 00 00 00 00 00 00 00 EB 00 AC 00 16 00 1B 00 1C 00 23 00 29 00 6B 00 00 00
00 00 00 00 00 00 01 01 00 00 00 00 06 01 02 03 04 06 07 05 01 04 05 06 0A 02 16 00 50 44 50 2E
58 62 6F 78 2E 47 75 69 74 61 72 2E 4A 61 67 75 61 72 27 00 57 69 6E 64 6F 77 73 2E 58 62 6F 78
2E 49 6E 70 75 74 2E 4E 61 76 69 67 61 74 69 6F 6E 43 6F 6E 74 72 6F 6C 6C 65 72 04 F6 6A 26 1A
46 3A E3 45 B9 B6 0F 2C 0B 2C 1E BE FE D2 DD EC 87 D3 94 42 BD 96 1A 71 2E 3D C7 7D E7 1F F3 B8
86 73 E9 40 A9 F8 2F 21 26 3A CF B7 56 FF 76 97 FD 9B 81 45 AD 45 B6 45 BB A5 26 D6 02 17 00 20
20 00 01 00 14 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 17 00 21 05 00 01 00 0C 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00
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
      { "Major": 1, "Minor": 0 }
    ],
    "SupportedAudioFormats": [],
    "SupportedInSystemCommands": [1, 2, 3, 4, 6, 7],
    "SupportedOutSystemCommands": [1, 4, 5, 6, 10],
    "PreferredTypes": [
      "PDP.Xbox.Guitar.Jaguar",
      "Windows.Xbox.Input.NavigationController"
    ],
    "SupportedInterfaces": [
      "1a266af6-3a46-45e3-b9b6-0f2c0b2c1ebe",
      "ecddd2fe-d387-4294-bd96-1a712e3dc77d", // Windows.Xbox.Input.IConsoleFunctionMap
      "b8f31fe7-7386-40e9-a9f8-2f21263acfb7", // Windows.Xbox.Input.INavigationController
      "9776ff56-9bfd-4581-ad45-b645bba526d6"  // Windows.Xbox.Input.IController
    ]
  },
  "Messages": [
    {
      "MessageType": 32,
      "MessageLength": 32,
      "DataType": "Custom",
      "IsSequenced": true,
      "IsDownstream": true,
      "Period": 0,
      "PersistenceTimeout": 0
    },
    {
      "MessageType": 33,
      "MessageLength": 5,
      "DataType": "Custom",
      "IsSequenced": true,
      "IsUpstream": true,
      "Period": 0,
      "PersistenceTimeout": 0
    }
  ]
}
```

</details>
