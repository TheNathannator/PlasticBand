# PDP Rock Band 4 Wireless Drumkit (Xbox One)

## GIP Hello

<details markdown="1">
<summary>Raw bytes</summary>

```plain
xx xx xx xx xx xx xx xx 6F 0E 71 01 01 00 00 00 07 00 1E 00 00 02 01 00 01 00 01 00
```

</details>

<details markdown="1">
<summary>Decoded</summary>

- Vendor ID: `0x0E6F`
- Product ID: `0x0171`
- Firmware version: 1.0.7.30
- Hardware version: 0.2
- RF protocol version: 1.0
- Security protocol version: 1.0
- GIP version: 1.0

</details>

## GIP Metadata

<details markdown="1">
<summary>Raw bytes</summary>

```plain
10 00 01 00 00 00 00 00 00 00 00 00 00 00 C3 00 9B 00 16 00 1B 00 1C 00 23 00 29 00 6A 00 00 00
00 00 00 00 00 00 01 01 00 00 00 00 06 01 02 03 04 06 07 05 01 04 05 06 0A 02 15 00 50 44 50 2E
58 62 6F 78 2E 44 72 75 6D 73 2E 54 61 62 6C 61 68 27 00 57 69 6E 64 6F 77 73 2E 58 62 6F 78 2E
49 6E 70 75 74 2E 4E 61 76 69 67 61 74 69 6F 6E 43 6F 6E 74 72 6F 6C 6C 65 72 03 B0 F9 03 A5 5E
95 C4 47 A2 ED B1 33 6F A7 70 3E E7 1F F3 B8 86 73 E9 40 A9 F8 2F 21 26 3A CF B7 56 FF 76 97 FD
9B 81 45 AD 45 B6 45 BB A5 26 D6 01 17 00 20 0A 00 01 00 14 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00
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
      "PDP.Xbox.Drums.Tablah",
      "Windows.Xbox.Input.NavigationController"
    ],
    "SupportedInterfaces": [
      "a503f9b0-955e-47c4-a2ed-b1336fa7703e",
      "b8f31fe7-7386-40e9-a9f8-2f21263acfb7", // Windows.Xbox.Input.INavigationController
      "9776ff56-9bfd-4581-ad45-b645bba526d6"  // Windows.Xbox.Input.IController
    ]
  },
  "Messages": [
    {
      "MessageType": 32,
      "MessageLength": 10,
      "DataType": "Custom",
      "IsSequenced": true,
      "IsDownstream": true,
      "Period": 0,
      "PersistenceTimeout": 0
    }
  ]
}
```

</details>
