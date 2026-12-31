# Disney Infinity Portal (Xbox One)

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
xx-xx-xx-xx-xx-xx-xx-xx-6F-0E-29-02-01-00-00-00-07-00-0C-00-00-01-01-00-01-00-01-00
```

</details>

<details markdown="1">
<summary>Decoded</summary>

- Vendor ID: `0x0E6F`
- Product ID: `0x0229`
- Firmware version: 1.0.7.12
- Hardware version: 0.1
- RF protocol version: 1.0
- Security protocol version: 1.0
- GIP version: 1.0

</details>

## GIP Metadata

<details markdown="1">
<summary>Raw bytes</summary>

```plain
10-00-01-00-00-00-00-00-00-00-00-00-00-00-8E-00-66-00-16-00-1B-00-1C-00-23-00-29-00-45-00-00-00
00-00-00-00-00-00-01-01-00-00-00-00-06-01-02-03-04-06-1F-05-01-04-05-06-1F-01-19-00-44-69-73-6E
65-79-2E-58-62-6F-78-2E-49-6E-66-69-6E-69-74-79-2E-42-61-73-65-02-3C-17-0D-E9-9B-30-A6-41-A4-77
82-6E-2C-97-D8-82-56-FF-76-97-FD-9B-81-45-AD-45-B6-45-BB-A5-26-D6-01-17-00-21-20-00-01-00-18-00
00-00-00-00-00-00-00-00-00-00-00-00-00-00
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
      "Disney.Xbox.Infinity.Base"
    ],
    "SupportedInterfaces": [
      "e90d173c-309b-41a6-a477-826e2c97d882",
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
