# Microsoft Xbox One Wireless Controller (Model 1697)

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
xx-xx-xx-xx-xx-xx-xx-xx-5E-04-DD-02-02-00-03-00-51-09-00-00-02-01-01-00-01-00-01-00
```

</details>

<details markdown="1">
<summary>Decoded</summary>

- Vendor ID: `0x045E`
- Product ID: `0x02DD`
- Firmware version: 2.3.2385.0
- Hardware version: 2.1
- RF protocol version: 1.0
- Security protocol version: 1.0
- GIP version: 1.0

</details>

## GIP Metadata

<details markdown="1">
<summary>Raw bytes</summary>

```plain
10-00-01-00-00-00-00-00-00-00-00-00-00-00-D6-00-97-00-16-00-37-00-38-00-41-00-49-00-66-00-00-00
00-00-00-00-00-00-08-01-00-00-00-01-00-01-00-01-00-02-00-01-00-03-00-02-00-00-00-02-00-01-00-02
00-02-00-02-00-03-00-00-08-01-02-03-04-06-07-0C-1E-07-01-04-05-06-0A-0C-1E-01-1A-00-57-69-6E-64
6F-77-73-2E-58-62-6F-78-2E-49-6E-70-75-74-2E-47-61-6D-65-70-61-64-03-56-FF-76-97-FD-9B-81-45-AD
45-B6-45-BB-A5-26-D6-2C-40-2E-08-DF-07-E1-45-A5-AB-A3-12-7A-F1-97-B5-E7-1F-F3-B8-86-73-E9-40-A9
F8-2F-21-26-3A-CF-B7-02-17-00-20-0E-00-01-00-10-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00-17
00-09-3C-00-01-00-08-00-00-00-00-00-00-00-00-00-00-00-00-00-00-00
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
      { "Major": 1, "Minor": 1 },
      { "Major": 1, "Minor": 2 },
      { "Major": 1, "Minor": 3 },
      { "Major": 2, "Minor": 0 },
      { "Major": 2, "Minor": 1 },
      { "Major": 2, "Minor": 2 },
      { "Major": 2, "Minor": 3 }
    ],
    "SupportedAudioFormats": [],
    "SupportedInSystemCommands": [1, 2, 3, 4, 6, 7, 12, 30],
    "SupportedOutSystemCommands": [1, 4, 5, 6, 10, 12, 30],
    "PreferredTypes": [
      "Windows.Xbox.Input.Gamepad"
    ],
    "SupportedInterfaces": [
      "9776ff56-9bfd-4581-ad45-b645bba526d6", // Windows.Xbox.Input.IController
      "082e402c-07df-45e1-a5ab-a3127af197b5", // Microsoft.Xbox.Input.IGamepad
      "b8f31fe7-7386-40e9-a9f8-2f21263acfb7"  // Windows.Xbox.Input.INavigationController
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
      "MessageType": 9,
      "MessageLength": 60,
      "DataType": "Custom",
      "IsUpstream": true,
      "Period": 0,
      "PersistenceTimeout": 0
    }
  ]
}
```

</details>
