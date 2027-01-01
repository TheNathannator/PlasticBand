# PDP Rock Band 4 Jaguar Wireless Guitar (Xbox One)

## GIP Hello

<details markdown="1">
<summary>Raw bytes</summary>

```plain
xx xx xx xx xx xx xx xx 6F 0E 70 01 01 00 00 00 0A 00 01 00 01 01 01 00 01 00 01 00
```

</details>

<details markdown="1">
<summary>Decoded</summary>

- Vendor ID: `0x0E6F`
- Product ID: `0x0170`
- Firmware version: 1.0.10.1
- Hardware version: 1.1
- RF protocol version: 1.0
- Security protocol version: 1.0
- GIP version: 1.0

</details>

## GIP Metadata

<details markdown="1">
<summary>Raw bytes</summary>

```plain
10 00 01 00 00 00 00 00 00 00 00 00 00 00 DB 00 9C 00 16 00 1B 00 1C 00 23 00 29 00 6B 00 00 00
00 00 00 00 00 00 01 01 00 00 00 00 06 01 02 03 04 06 07 05 01 04 05 06 0A 02 16 00 50 44 50 2E
58 62 6F 78 2E 47 75 69 74 61 72 2E 4A 61 67 75 61 72 27 00 57 69 6E 64 6F 77 73 2E 58 62 6F 78
2E 49 6E 70 75 74 2E 4E 61 76 69 67 61 74 69 6F 6E 43 6F 6E 74 72 6F 6C 6C 65 72 03 F6 6A 26 1A
46 3A E3 45 B9 B6 0F 2C 0B 2C 1E BE E7 1F F3 B8 86 73 E9 40 A9 F8 2F 21 26 3A CF B7 56 FF 76 97
FD 9B 81 45 AD 45 B6 45 BB A5 26 D6 02 17 00 20 0E 00 01 00 14 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 17 00 21 05 00 01 00 0C 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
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
      "b8f31fe7-7386-40e9-a9f8-2f21263acfb7", // Windows.Xbox.Input.INavigationController
      "9776ff56-9bfd-4581-ad45-b645bba526d6"  // Windows.Xbox.Input.IController
    ]
  },
  "Messages": [
    {
      "MessageType": 32,
      "MessageLength": 14,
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
