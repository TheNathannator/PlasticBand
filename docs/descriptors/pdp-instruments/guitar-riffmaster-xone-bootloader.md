# PDP Riffmaster Guitar Bootloader (Xbox)

The bootloader for the Riffmaster still functions as a GIP device and has unique metadata.

## USB Descriptors

TODO

<!--
<details markdown="1">
<summary>TDD Output</summary>

Collected with [TDD](https://www.thesycon.de/eng/usb_descriptordumper.shtml) on Windows.

```plain
```

</details>

-OR-

<details markdown="1">
<summary>dmesg output</summary>

Collected with dmesg on Linux.

```plain
```

</details>
-->

## GIP Hello

<details markdown="1">
<summary>Raw bytes</summary>

```plain
xx xx xx xx xx xx xx xx 6F 0E 47 02 01 00 00 00 00 00 10 00 01 00 01 00 01 00 01 00
```

</details>

<details markdown="1">
<summary>Decoded</summary>

- Vendor ID: `0x0E6F`
- Product ID: `0x0247`
- Firmware version: 1.0.0.16
- Hardware version: 1.0
- RF protocol version: 1.0
- Security protocol version: 1.0
- GIP version: 1.0

</details>

## GIP Metadata

<details markdown="1">
<summary>Raw bytes</summary>

```plain
10 00 01 00 00 00 00 00 00 00 00 00 00 00 56 01 A4 00 16 00 1B 00 1C 00 23 00 29 00 73 00 00 00
00 00 00 00 00 00 01 01 00 00 00 00 06 01 02 03 04 06 07 05 01 04 05 06 0A 02 1E 00 50 44 50 2E
58 62 6F 78 2E 43 6F 6E 74 72 6F 6C 6C 65 72 2E 42 6F 6F 74 6C 6F 61 64 65 72 27 00 57 69 6E 64
6F 77 73 2E 58 62 6F 78 2E 49 6E 70 75 74 2E 4E 61 76 69 67 61 74 69 6F 6E 43 6F 6E 74 72 6F 6C
6C 65 72 03 DA 12 7C 06 CC E0 7F 45 A1 E8 D8 B3 89 95 81 39 E7 1F F3 B8 86 73 E9 40 A9 F8 2F 21
26 3A CF B7 56 FF 76 97 FD 9B 81 45 AD 45 B6 45 BB A5 26 D6 07 17 00 20 3C 00 01 00 10 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 17 00 21 3C 00 01 00 10 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 17 00 30 3C 00 01 00 18 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 17 00 31 3C 00 01
00 18 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 17 00 32 3C 00 01 00 18 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 17 00 33 3C 00 01 00 18 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 17
00 34 3C 00 01 00 18 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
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
      "PDP.Xbox.Controller.Bootloader",
      "Windows.Xbox.Input.NavigationController"
    ],
    "SupportedInterfaces": [
      "067c12da-e0cc-457f-a1e8-d8b389958139",
      "b8f31fe7-7386-40e9-a9f8-2f21263acfb7", // Windows.Xbox.Input.INavigationController
      "9776ff56-9bfd-4581-ad45-b645bba526d6"  // Windows.Xbox.Input.IController
    ]
  },
  "Messages": [
    {
      "MessageType": 32,
      "MessageLength": 60,
      "DataType": "Custom",
      "IsDownstream": true,
      "Period": 0,
      "PersistenceTimeout": 0
    },
    {
      "MessageType": 33,
      "MessageLength": 60,
      "DataType": "Custom",
      "IsDownstream": true,
      "Period": 0,
      "PersistenceTimeout": 0
    },
    {
      "MessageType": 48,
      "MessageLength": 60,
      "DataType": "Custom",
      "IsUpstream": true,
      "IsDownstream": true,
      "Period": 0,
      "PersistenceTimeout": 0
    },
    {
      "MessageType": 49,
      "MessageLength": 60,
      "DataType": "Custom",
      "IsUpstream": true,
      "IsDownstream": true,
      "Period": 0,
      "PersistenceTimeout": 0
    },
    {
      "MessageType": 50,
      "MessageLength": 60,
      "DataType": "Custom",
      "IsUpstream": true,
      "IsDownstream": true,
      "Period": 0,
      "PersistenceTimeout": 0
    },
    {
      "MessageType": 51,
      "MessageLength": 60,
      "DataType": "Custom",
      "IsUpstream": true,
      "IsDownstream": true,
      "Period": 0,
      "PersistenceTimeout": 0
    },
    {
      "MessageType": 52,
      "MessageLength": 60,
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
