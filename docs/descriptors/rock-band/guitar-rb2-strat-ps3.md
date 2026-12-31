# Mad Catz Rock Band 2 Stratocaster Guitar (PS3)

## USB Descriptors

<details markdown="1">
<summary>dmesg output</summary>

Collected with dmesg on Linux.

```plain
usb 3-13: new full-speed USB device number 32 using xhci_hcd
usb 3-13: New USB device found, idVendor=0f30, idProduct=001c, bcdDevice= 3.13
usb 3-13: New USB device strings: Mfr=1, Product=2, SerialNumber=0
usb 3-13: Product: Љ
usb 3-13: Manufacturer: Љ
hub 3-13:1.0: USB hub found
hub 3-13:1.0: 1 port detected
usb 3-13.1: new full-speed USB device number 33 using xhci_hcd
usb 3-13.1: New USB device found, idVendor=12ba, idProduct=0200, bcdDevice= 3.13
usb 3-13.1: New USB device strings: Mfr=1, Product=2, SerialNumber=0
usb 3-13.1: Product: Harmonix Guitar for PlayStation®3
usb 3-13.1: Manufacturer: Licensed by Sony Computer Entertainment America
input: Licensed by Sony Computer Entertainment America Harmonix Guitar for PlayStation®3 as [...]
hid-generic 0003:12BA:0200.0020: input,hidraw2: USB HID v1.01 Gamepad [Licensed by Sony Computer Entertainment America Harmonix Guitar for PlayStation®3] on [...]

Descriptors:

RB Device - HUB
0x12,        // bLength
0x01,        // bDescriptorType (Device)
0x10, 0x01,  // bcdUSB 1.10
0x09,        // bDeviceClass (Hub)
0x01,        // bDeviceSubClass
0x00,        // bDeviceProtocol (Full Speed Hub)
0x08,        // bMaxPacketSize0 8
0x30, 0x0F,  // idVendor 0x0F30
0x1C, 0x00,  // idProduct 0x1C
0x13, 0x03,  // bcdDevice 6.13
0x01,        // iManufacturer (String Index)
0x02,        // iProduct (String Index)
0x00,        // iSerialNumber (String Index)
0x01,        // bNumConfigurations 1

// 18 bytes

RB Config - HUB
0x09,        // bLength
0x02,        // bDescriptorType (Configuration)
0x19, 0x00,  // wTotalLength 25
0x01,        // bNumInterfaces 1
0x01,        // bConfigurationValue
0x00,        // iConfiguration (String Index)
0x80,        // bmAttributes
0x32,        // bMaxPower 100mA

0x09,        // bLength
0x04,        // bDescriptorType (Interface)
0x00,        // bInterfaceNumber 0
0x00,        // bAlternateSetting
0x01,        // bNumEndpoints 1
0x09,        // bInterfaceClass
0x01,        // bInterfaceSubClass
0x00,        // bInterfaceProtocol
0x00,        // iInterface (String Index)

0x07,        // bLength
0x05,        // bDescriptorType (Endpoint)
0x81,        // bEndpointAddress (IN/D2H)
0x03,        // bmAttributes (Interrupt)
0x01, 0x00,  // wMaxPacketSize 1
0xFF,        // bInterval 255 (unit depends on device speed)

// 25 bytes

RB Device
0x12,        // bLength
0x01,        // bDescriptorType (Device)
0x10, 0x01,  // bcdUSB 1.10
0x00,        // bDeviceClass (Use class information in the Interface Descriptors)
0x00,        // bDeviceSubClass
0x00,        // bDeviceProtocol
0x08,        // bMaxPacketSize0 8
0xBA, 0x12,  // idVendor 0x12BA
0x00, 0x02,  // idProduct 0x0200
0x13, 0x03,  // bcdDevice 6.13
0x01,        // iManufacturer (String Index)
0x02,        // iProduct (String Index)
0x00,        // iSerialNumber (String Index)
0x01,        // bNumConfigurations 1

// 18 bytes

RB Config
0x09,        // bLength
0x02,        // bDescriptorType (Configuration)
0x29, 0x00,  // wTotalLength 41
0x01,        // bNumInterfaces 1
0x01,        // bConfigurationValue
0x00,        // iConfiguration (String Index)
0x80,        // bmAttributes
0x32,        // bMaxPower 100mA

0x09,        // bLength
0x04,        // bDescriptorType (Interface)
0x00,        // bInterfaceNumber 0
0x00,        // bAlternateSetting
0x02,        // bNumEndpoints 2
0x03,        // bInterfaceClass
0x00,        // bInterfaceSubClass
0x00,        // bInterfaceProtocol
0x00,        // iInterface (String Index)

0x09,        // bLength
0x21,        // bDescriptorType (HID)
0x01, 0x01,  // bcdHID 1.01
0x00,        // bCountryCode
0x01,        // bNumDescriptors
0x22,        // bDescriptorType[0] (HID)
0x89, 0x00,  // wDescriptorLength[0] 137

0x07,        // bLength
0x05,        // bDescriptorType (Endpoint)
0x81,        // bEndpointAddress (IN/D2H)
0x03,        // bmAttributes (Interrupt)
0x40, 0x00,  // wMaxPacketSize 64
0x0A,        // bInterval 10 (unit depends on device speed)

0x07,        // bLength
0x05,        // bDescriptorType (Endpoint)
0x02,        // bEndpointAddress (OUT/H2D)
0x03,        // bmAttributes (Interrupt)
0x40, 0x00,  // wMaxPacketSize 64
0x01,        // bInterval 1 (unit depends on device speed)

// 41 bytes


RB HID
0x05, 0x01,        // Usage Page (Generic Desktop Ctrls)
0x09, 0x05,        // Usage (Game Pad)
0xA1, 0x01,        // Collection (Application)
0x15, 0x00,        //   Logical Minimum (0)
0x25, 0x01,        //   Logical Maximum (1)
0x35, 0x00,        //   Physical Minimum (0)
0x45, 0x01,        //   Physical Maximum (1)
0x75, 0x01,        //   Report Size (1)
0x95, 0x0D,        //   Report Count (13)
0x05, 0x09,        //   Usage Page (Button)
0x19, 0x01,        //   Usage Minimum (0x01)
0x29, 0x0D,        //   Usage Maximum (0x0D)
0x81, 0x02,        //   Input (Data,Var,Abs,No Wrap,Linear,Preferred State,No Null Position)
0x95, 0x03,        //   Report Count (3)
0x81, 0x01,        //   Input (Const,Array,Abs,No Wrap,Linear,Preferred State,No Null Position)
0x05, 0x01,        //   Usage Page (Generic Desktop Ctrls)
0x25, 0x07,        //   Logical Maximum (7)
0x46, 0x3B, 0x01,  //   Physical Maximum (315)
0x75, 0x04,        //   Report Size (4)
0x95, 0x01,        //   Report Count (1)
0x65, 0x14,        //   Unit (System: English Rotation, Length: Centimeter)
0x09, 0x39,        //   Usage (Hat switch)
0x81, 0x42,        //   Input (Data,Var,Abs,No Wrap,Linear,Preferred State,Null State)
0x65, 0x00,        //   Unit (None)
0x95, 0x01,        //   Report Count (1)
0x81, 0x01,        //   Input (Const,Array,Abs,No Wrap,Linear,Preferred State,No Null Position)
0x26, 0xFF, 0x00,  //   Logical Maximum (255)
0x46, 0xFF, 0x00,  //   Physical Maximum (255)
0x09, 0x30,        //   Usage (X)
0x09, 0x31,        //   Usage (Y)
0x09, 0x32,        //   Usage (Z)
0x09, 0x35,        //   Usage (Rz)
0x75, 0x08,        //   Report Size (8)
0x95, 0x04,        //   Report Count (4)
0x81, 0x02,        //   Input (Data,Var,Abs,No Wrap,Linear,Preferred State,No Null Position)
0x06, 0x00, 0xFF,  //   Usage Page (Vendor Defined 0xFF00)
0x09, 0x20,        //   Usage (0x20)
0x09, 0x21,        //   Usage (0x21)
0x09, 0x22,        //   Usage (0x22)
0x09, 0x23,        //   Usage (0x23)
0x09, 0x24,        //   Usage (0x24)
0x09, 0x25,        //   Usage (0x25)
0x09, 0x26,        //   Usage (0x26)
0x09, 0x27,        //   Usage (0x27)
0x09, 0x28,        //   Usage (0x28)
0x09, 0x29,        //   Usage (0x29)
0x09, 0x2A,        //   Usage (0x2A)
0x09, 0x2B,        //   Usage (0x2B)
0x95, 0x0C,        //   Report Count (12)
0x81, 0x02,        //   Input (Data,Var,Abs,No Wrap,Linear,Preferred State,No Null Position)
0x0A, 0x21, 0x26,  //   Usage (0x2621)
0x95, 0x08,        //   Report Count (8)
0xB1, 0x02,        //   Feature (Data,Var,Abs,No Wrap,Linear,Preferred State,No Null Position,Non-volatile)
0x0A, 0x21, 0x26,  //   Usage (0x2621)
0x91, 0x02,        //   Output (Data,Var,Abs,No Wrap,Linear,Preferred State,No Null Position,Non-volatile)
0x26, 0xFF, 0x03,  //   Logical Maximum (1023)
0x46, 0xFF, 0x03,  //   Physical Maximum (1023)
0x09, 0x2C,        //   Usage (0x2C)
0x09, 0x2D,        //   Usage (0x2D)
0x09, 0x2E,        //   Usage (0x2E)
0x09, 0x2F,        //   Usage (0x2F)
0x75, 0x10,        //   Report Size (16)
0x95, 0x04,        //   Report Count (4)
0x81, 0x02,        //   Input (Data,Var,Abs,No Wrap,Linear,Preferred State,No Null Position)
0xC0,              // End Collection

// 137 bytes
```

</details>

## HID Report Descriptor

<details markdown="1">
<summary>Raw bytes</summary>

<!-- TODO: what was this dumped with? -->

```plain
05 01 09 05 A1 01 15 00 25 01 35 00 45 01 75 01 95 0D 05 09 19 01 29 0D 81 02 95 03 81 01 05 01
25 07 46 3B 01 75 04 95 01 65 14 09 39 81 42 65 00 95 01 81 01 26 FF 00 46 FF 00 09 30 09 31 09
32 09 35 75 08 95 04 81 02 06 00 FF 09 20 09 21 09 22 09 23 09 24 09 25 09 26 09 27 09 28 09 29
09 2A 09 2B 95 0C 81 02 0A 21 26 95 08 B1 02 0A 21 26 91 02 26 FF 03 46 FF 03 09 2C 09 2D 09 2E
09 2F 75 10 95 04 81 02 C0
```

</details>

<details markdown="1">
<summary>Decoded</summary>

Decoded with [hidrdd](https://github.com/abend0c1/hidrdd).

```cpp
//--------------------------------------------------------------------------------
// Decoded Application Collection
//--------------------------------------------------------------------------------

/*
05 01        (GLOBAL) USAGE_PAGE         0x0001 Generic Desktop Page
09 05        (LOCAL)  USAGE              0x00010005 Game Pad (Application Collection)
A1 01        (MAIN)   COLLECTION         0x01 Application (Usage=0x00010005: Page=Generic Desktop Page, Usage=Game Pad, Type=Application Collection)
15 00          (GLOBAL) LOGICAL_MINIMUM    0x00 (0)  <-- Info: Consider replacing 15 00 with 14
25 01          (GLOBAL) LOGICAL_MAXIMUM    0x01 (1)
35 00          (GLOBAL) PHYSICAL_MINIMUM   0x00 (0)  <-- Info: Consider replacing 35 00 with 34
45 01          (GLOBAL) PHYSICAL_MAXIMUM   0x01 (1)
75 01          (GLOBAL) REPORT_SIZE        0x01 (1) Number of bits per field
95 0D          (GLOBAL) REPORT_COUNT       0x0D (13) Number of fields
05 09          (GLOBAL) USAGE_PAGE         0x0009 Button Page
19 01          (LOCAL)  USAGE_MINIMUM      0x00090001 Button 1 Primary/trigger (Selector, On/Off Control, Momentary Control, or One Shot Control)
29 0D          (LOCAL)  USAGE_MAXIMUM      0x0009000D Button 13 (Selector, On/Off Control, Momentary Control, or One Shot Control)
81 02          (MAIN)   INPUT              0x00000002 (13 fields x 1 bit) 0=Data 1=Variable 0=Absolute 0=NoWrap 0=Linear 0=PrefState 0=NoNull 0=NonVolatile 0=Bitmap
95 03          (GLOBAL) REPORT_COUNT       0x03 (3) Number of fields
81 01          (MAIN)   INPUT              0x00000001 (3 fields x 1 bit) 1=Constant 0=Array 0=Absolute
05 01          (GLOBAL) USAGE_PAGE         0x0001 Generic Desktop Page
25 07          (GLOBAL) LOGICAL_MAXIMUM    0x07 (7)
46 3B01        (GLOBAL) PHYSICAL_MAXIMUM   0x013B (315)
75 04          (GLOBAL) REPORT_SIZE        0x04 (4) Number of bits per field
95 01          (GLOBAL) REPORT_COUNT       0x01 (1) Number of fields
65 14          (GLOBAL) UNIT               0x14 Rotation in degrees [1° units] (4=System=English Rotation, 1=Rotation=Degrees)
09 39          (LOCAL)  USAGE              0x00010039 Hat switch (Dynamic Value)
81 42          (MAIN)   INPUT              0x00000042 (1 field x 4 bits) 0=Data 1=Variable 0=Absolute 0=NoWrap 0=Linear 0=PrefState 1=Null 0=NonVolatile 0=Bitmap
65 00          (GLOBAL) UNIT               0x00 No unit (0=None)  <-- Info: Consider replacing 65 00 with 64
95 01          (GLOBAL) REPORT_COUNT       0x01 (1) Number of fields <-- Redundant: REPORT_COUNT is already 1
81 01          (MAIN)   INPUT              0x00000001 (1 field x 4 bits) 1=Constant 0=Array 0=Absolute
26 FF00        (GLOBAL) LOGICAL_MAXIMUM    0x00FF (255)
46 FF00        (GLOBAL) PHYSICAL_MAXIMUM   0x00FF (255)
09 30          (LOCAL)  USAGE              0x00010030 X (Dynamic Value)
09 31          (LOCAL)  USAGE              0x00010031 Y (Dynamic Value)
09 32          (LOCAL)  USAGE              0x00010032 Z (Dynamic Value)
09 35          (LOCAL)  USAGE              0x00010035 Rz (Dynamic Value)
75 08          (GLOBAL) REPORT_SIZE        0x08 (8) Number of bits per field
95 04          (GLOBAL) REPORT_COUNT       0x04 (4) Number of fields
81 02          (MAIN)   INPUT              0x00000002 (4 fields x 8 bits) 0=Data 1=Variable 0=Absolute 0=NoWrap 0=Linear 0=PrefState 0=NoNull 0=NonVolatile 0=Bitmap
06 00FF        (GLOBAL) USAGE_PAGE         0xFF00 Vendor-defined
09 20          (LOCAL)  USAGE              0xFF000020 <-- Warning: Undocumented usage (document it by inserting 0020 into file FF00.conf)
09 21          (LOCAL)  USAGE              0xFF000021 <-- Warning: Undocumented usage (document it by inserting 0021 into file FF00.conf)
09 22          (LOCAL)  USAGE              0xFF000022 <-- Warning: Undocumented usage (document it by inserting 0022 into file FF00.conf)
09 23          (LOCAL)  USAGE              0xFF000023 <-- Warning: Undocumented usage (document it by inserting 0023 into file FF00.conf)
09 24          (LOCAL)  USAGE              0xFF000024 <-- Warning: Undocumented usage (document it by inserting 0024 into file FF00.conf)
09 25          (LOCAL)  USAGE              0xFF000025 <-- Warning: Undocumented usage (document it by inserting 0025 into file FF00.conf)
09 26          (LOCAL)  USAGE              0xFF000026 <-- Warning: Undocumented usage (document it by inserting 0026 into file FF00.conf)
09 27          (LOCAL)  USAGE              0xFF000027 <-- Warning: Undocumented usage (document it by inserting 0027 into file FF00.conf)
09 28          (LOCAL)  USAGE              0xFF000028 <-- Warning: Undocumented usage (document it by inserting 0028 into file FF00.conf)
09 29          (LOCAL)  USAGE              0xFF000029 <-- Warning: Undocumented usage (document it by inserting 0029 into file FF00.conf)
09 2A          (LOCAL)  USAGE              0xFF00002A <-- Warning: Undocumented usage (document it by inserting 002A into file FF00.conf)
09 2B          (LOCAL)  USAGE              0xFF00002B <-- Warning: Undocumented usage (document it by inserting 002B into file FF00.conf)
95 0C          (GLOBAL) REPORT_COUNT       0x0C (12) Number of fields
81 02          (MAIN)   INPUT              0x00000002 (12 fields x 8 bits) 0=Data 1=Variable 0=Absolute 0=NoWrap 0=Linear 0=PrefState 0=NoNull 0=NonVolatile 0=Bitmap
0A 2126        (LOCAL)  USAGE              0xFF002621 <-- Warning: Undocumented usage (document it by inserting 2621 into file FF00.conf)
95 08          (GLOBAL) REPORT_COUNT       0x08 (8) Number of fields
B1 02          (MAIN)   FEATURE            0x00000002 (8 fields x 8 bits) 0=Data 1=Variable 0=Absolute 0=NoWrap 0=Linear 0=PrefState 0=NoNull 0=NonVolatile 0=Bitmap
0A 2126        (LOCAL)  USAGE              0xFF002621 <-- Warning: Undocumented usage (document it by inserting 2621 into file FF00.conf)
91 02          (MAIN)   OUTPUT             0x00000002 (8 fields x 8 bits) 0=Data 1=Variable 0=Absolute 0=NoWrap 0=Linear 0=PrefState 0=NoNull 0=NonVolatile 0=Bitmap
26 FF03        (GLOBAL) LOGICAL_MAXIMUM    0x03FF (1023)
46 FF03        (GLOBAL) PHYSICAL_MAXIMUM   0x03FF (1023)
09 2C          (LOCAL)  USAGE              0xFF00002C <-- Warning: Undocumented usage (document it by inserting 002C into file FF00.conf)
09 2D          (LOCAL)  USAGE              0xFF00002D <-- Warning: Undocumented usage (document it by inserting 002D into file FF00.conf)
09 2E          (LOCAL)  USAGE              0xFF00002E <-- Warning: Undocumented usage (document it by inserting 002E into file FF00.conf)
09 2F          (LOCAL)  USAGE              0xFF00002F <-- Warning: Undocumented usage (document it by inserting 002F into file FF00.conf)
75 10          (GLOBAL) REPORT_SIZE        0x10 (16) Number of bits per field
95 04          (GLOBAL) REPORT_COUNT       0x04 (4) Number of fields
81 02          (MAIN)   INPUT              0x00000002 (4 fields x 16 bits) 0=Data 1=Variable 0=Absolute 0=NoWrap 0=Linear 0=PrefState 0=NoNull 0=NonVolatile 0=Bitmap
C0           (MAIN)   END_COLLECTION     Application  <-- Warning: Physical units are still in effect PHYSICAL(MIN=0,MAX=1023) UNIT(0x00000000,EXP=0)
*/

//--------------------------------------------------------------------------------
// Vendor-defined featureReport (Device <-> Host)
//--------------------------------------------------------------------------------

typedef struct
{
                                                     // No REPORT ID byte
                                                     // Collection: CA:GamePad
  uint8_t  VEN_GamePad2621[8];                       // Usage 0xFF002621: , Value = 0 to 255, Physical = Value
} featureReport_t;


//--------------------------------------------------------------------------------
// Button Page inputReport (Device --> Host)
//--------------------------------------------------------------------------------

typedef struct
{
                                                     // No REPORT ID byte
                                                     // Collection: CA:GamePad
  uint8_t  BTN_GamePadButton1 : 1;                   // Usage 0x00090001: Button 1 Primary/trigger, Value = 0 to 1, Physical = Value
  uint8_t  BTN_GamePadButton2 : 1;                   // Usage 0x00090002: Button 2 Secondary, Value = 0 to 1, Physical = Value
  uint8_t  BTN_GamePadButton3 : 1;                   // Usage 0x00090003: Button 3 Tertiary, Value = 0 to 1, Physical = Value
  uint8_t  BTN_GamePadButton4 : 1;                   // Usage 0x00090004: Button 4, Value = 0 to 1, Physical = Value
  uint8_t  BTN_GamePadButton5 : 1;                   // Usage 0x00090005: Button 5, Value = 0 to 1, Physical = Value
  uint8_t  BTN_GamePadButton6 : 1;                   // Usage 0x00090006: Button 6, Value = 0 to 1, Physical = Value
  uint8_t  BTN_GamePadButton7 : 1;                   // Usage 0x00090007: Button 7, Value = 0 to 1, Physical = Value
  uint8_t  BTN_GamePadButton8 : 1;                   // Usage 0x00090008: Button 8, Value = 0 to 1, Physical = Value
  uint8_t  BTN_GamePadButton9 : 1;                   // Usage 0x00090009: Button 9, Value = 0 to 1, Physical = Value
  uint8_t  BTN_GamePadButton10 : 1;                  // Usage 0x0009000A: Button 10, Value = 0 to 1, Physical = Value
  uint8_t  BTN_GamePadButton11 : 1;                  // Usage 0x0009000B: Button 11, Value = 0 to 1, Physical = Value
  uint8_t  BTN_GamePadButton12 : 1;                  // Usage 0x0009000C: Button 12, Value = 0 to 1, Physical = Value
  uint8_t  BTN_GamePadButton13 : 1;                  // Usage 0x0009000D: Button 13, Value = 0 to 1, Physical = Value
  uint8_t  : 1;                                      // Pad
  uint8_t  : 1;                                      // Pad
  uint8_t  : 1;                                      // Pad
  uint8_t  GD_GamePadHatSwitch : 4;                  // Usage 0x00010039: Hat switch, Value = 0 to 7, Physical = Value x 45 in degrees
  uint8_t  : 4;                                      // Pad
  uint8_t  GD_GamePadX;                              // Usage 0x00010030: X, Value = 0 to 255, Physical = Value
  uint8_t  GD_GamePadY;                              // Usage 0x00010031: Y, Value = 0 to 255, Physical = Value
  uint8_t  GD_GamePadZ;                              // Usage 0x00010032: Z, Value = 0 to 255, Physical = Value
  uint8_t  GD_GamePadRz;                             // Usage 0x00010035: Rz, Value = 0 to 255, Physical = Value
  uint8_t  VEN_GamePad0020;                          // Usage 0xFF000020: , Value = 0 to 255, Physical = Value
  uint8_t  VEN_GamePad0021;                          // Usage 0xFF000021: , Value = 0 to 255, Physical = Value
  uint8_t  VEN_GamePad0022;                          // Usage 0xFF000022: , Value = 0 to 255, Physical = Value
  uint8_t  VEN_GamePad0023;                          // Usage 0xFF000023: , Value = 0 to 255, Physical = Value
  uint8_t  VEN_GamePad0024;                          // Usage 0xFF000024: , Value = 0 to 255, Physical = Value
  uint8_t  VEN_GamePad0025;                          // Usage 0xFF000025: , Value = 0 to 255, Physical = Value
  uint8_t  VEN_GamePad0026;                          // Usage 0xFF000026: , Value = 0 to 255, Physical = Value
  uint8_t  VEN_GamePad0027;                          // Usage 0xFF000027: , Value = 0 to 255, Physical = Value
  uint8_t  VEN_GamePad0028;                          // Usage 0xFF000028: , Value = 0 to 255, Physical = Value
  uint8_t  VEN_GamePad0029;                          // Usage 0xFF000029: , Value = 0 to 255, Physical = Value
  uint8_t  VEN_GamePad002A;                          // Usage 0xFF00002A: , Value = 0 to 255, Physical = Value
  uint8_t  VEN_GamePad002B;                          // Usage 0xFF00002B: , Value = 0 to 255, Physical = Value
  uint16_t VEN_GamePad002C;                          // Usage 0xFF00002C: , Value = 0 to 1023, Physical = Value <-- Error: Field not aligned on 16-bit boundary <-- Info: Need 8 padding bits before this field
  uint16_t VEN_GamePad002D;                          // Usage 0xFF00002D: , Value = 0 to 1023, Physical = Value <-- Error: Field not aligned on 16-bit boundary <-- Info: Need 8 padding bits before this field
  uint16_t VEN_GamePad002E;                          // Usage 0xFF00002E: , Value = 0 to 1023, Physical = Value <-- Error: Field not aligned on 16-bit boundary <-- Info: Need 8 padding bits before this field
  uint16_t VEN_GamePad002F;                          // Usage 0xFF00002F: , Value = 0 to 1023, Physical = Value <-- Error: Field not aligned on 16-bit boundary <-- Info: Need 8 padding bits before this field
} inputReport_t;


//--------------------------------------------------------------------------------
// Vendor-defined outputReport (Device <-- Host)
//--------------------------------------------------------------------------------

typedef struct
{
                                                     // No REPORT ID byte
                                                     // Collection: CA:GamePad
  uint8_t  VEN_GamePad2621[8];                       // Usage 0xFF002621: , Value = 0 to 255, Physical = Value
} outputReport_t;
```

</details>

## HID Feature Reports

### PS3 Feature Report

TODO

<!--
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
-->
