# Lego Dimensions Portal (Xbox One)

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
xx xx xx xx xx xx xx xx 6F 0E 41 01 01 00 00 00 07 00 04 00 00 01 01 00 01 00 01 00
```

</details>

<details markdown="1">
<summary>Decoded</summary>

0E6F
0141
0001-0000-0007-0004
00-01
01-00
01-00
01-00

- Vendor ID: `0x0E6F`
- Product ID: `0x0141`
- Firmware version: 1.0.7.4
- Hardware version: 0.1
- RF protocol version: 1.0
- Security protocol version: 1.0
- GIP version: 1.0

</details>

## GIP Metadata

<details markdown="1">
<summary>Raw bytes</summary>

```plain
10 00 01 00 00 00 00 00 00 00 00 00 00 00 94 00 6C 00 16 00 1B 00 1C 00 23 00 29 00 4B 00 00 00
00 00 00 00 00 00 01 01 00 00 00 00 06 01 02 03 04 06 1F 05 01 04 05 06 1F 01 1F 00 54 54 47 61
6D 65 73 2E 58 62 6F 78 2E 44 69 6D 65 6E 73 69 6F 6E 73 2E 47 61 74 65 77 61 79 02 17 36 C0 53
67 8C 43 46 9A A6 3F 5C 22 84 F5 92 56 FF 76 97 FD 9B 81 45 AD 45 B6 45 BB A5 26 D6 01 17 00 21
20 00 01 00 18 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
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
      "TTGames.Xbox.Dimensions.Gateway"
    ],
    "SupportedInterfaces": [
      "53c03617-8c67-4643-9aa6-3f5c2284f592",
      "9776ff56-9bfd-4581-ad45-b645bba526d6" // Windows.Xbox.Input.IController
    ]
  },
  "Messages": [
    {
      "MessageType": 33,
      "MessageLength": 32,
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
