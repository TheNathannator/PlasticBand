# PS3 Device Descriptors Template

## USB Descriptors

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

## HID Report Descriptor

<details markdown="1">
<summary>Raw bytes</summary>

Dumped with usbhid-dump on Linux.

-OR-

Reconstructed with hidapi on Windows.

```plain
```

</details>

<details markdown="1">
<summary>Decoded</summary>

Decoded with [hidrdd](https://github.com/abend0c1/hidrdd).

```cpp
```

</details>

## HID Feature Reports

### PS3 Feature Report

<details markdown="1">
<summary>Raw bytes</summary>

```plain
```

</details>

<details markdown="1">
<summary>Decoded</summary>

(Refer to the [PS3 feature report definition](../../protocols/ps3.md#feature-report) for decoding.)

- Feature usage: `0x2621`
- Protocol version: `0x01`
- Supported features: pressure? motion? LEDs? (`0x0X`)

</details>
