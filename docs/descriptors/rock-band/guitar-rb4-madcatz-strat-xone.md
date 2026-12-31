# Mad Catz Rock Band 4 Stratocaster Wireless Guitar (Xbox One)

## GIP Hello

<details markdown="1">
<summary>Raw bytes</summary>

```plain
xx-xx-xx-xx-xx-xx-xx-xx-38-07-61-41-01-00-00-00-E5-00-00-00-00-02-01-00-01-00-01-00
```

</details>

<details markdown="1">
<summary>Decoded</summary>

- Vendor ID: `0x0738`
- Product ID: `0x4161`
- Firmware version: 1.0.229.0
- Hardware version: 0.2
- RF protocol version: 1.0
- Security protocol version: 1.0
- GIP version: 1.0

</details>

## GIP Metadata

<details markdown="1">
<summary>Raw bytes</summary>

```plain
10-00-01-00-00-00-00-00-00-00-00-00-00-00-E5-00-A6-00-16-00-1B-00-1C-00-23-00-29-00-75-00-00-00
00-00-00-00-00-00-01-01-00-00-00-00-06-01-02-03-04-06-07-05-01-04-05-06-0A-02-20-00-4D-61-64-43
61-74-7A-2E-58-62-6F-78-2E-47-75-69-74-61-72-2E-53-74-72-61-74-6F-63-61-73-74-65-72-27-00-57-69
6E-64-6F-77-73-2E-58-62-6F-78-2E-49-6E-70-75-74-2E-4E-61-76-69-67-61-74-69-6F-6E-43-6F-6E-74-72
6F-6C-6C-65-72-03-38-E4-2A-0D-7D-7F-33-49-86-93-30-FC-55-01-8E-77-E7-1F-F3-B8-86-73-E9-40-A9-F8
2F-21-26-3A-CF-B7-56-FF-76-97-FD-9B-81-45-AD-45-B6-45-BB-A5-26-D6-02-17-00-20-0E-00-01-00-14-00
00-00-00-00-00-00-00-00-00-00-00-00-00-00-17-00-21-05-00-01-00-0C-00-00-00-00-00-00-00-00-00-00
00-00-00-00-00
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
      "MadCatz.Xbox.Guitar.Stratocaster",
      "Windows.Xbox.Input.NavigationController"
    ],
    "SupportedInterfaces": [
      "0d2ae438-7f7d-4933-8693-30fc55018e77",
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
