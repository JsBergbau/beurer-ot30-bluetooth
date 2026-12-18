# Beurer OT30 – Web Bluetooth Basal Thermometer Reader

Read your Beurer OT 30 BasalControl Smart (Joytech DMT-4751) directly in a web browser, without installing the Ovy app or another proprietary mobile app. This open-source Web Bluetooth tool retrieves the stored basal body temperature (BBT) measurements, exports them as CSV or JSON, synchronizes the device clock and changes the thermometer's settings.

The project is also intended to provide the protocol documentation and a working reference implementation for adding Bluetooth thermometer support to [drip](https://gitlab.com/bloodyhealth/drip), the open-source menstrual cycle and fertility awareness app for Android and iOS. The web reader works on its own; you do not need drip to use it. Direct integration into drip is a goal, not a feature that has already been implemented.

[Compatible thermometers](#compatible-thermometers) · [Troubleshooting](#troubleshooting) · [Bluetooth protocol reference](#bluetooth-protocol-reference) · [Development and contributions](#development)

<!--TOC-->

# Table of Contents

- [Beurer OT30 – Web Bluetooth Basal Thermometer Reader](#beurer-ot30--web-bluetooth-basal-thermometer-reader)
  - [Using the web reader](#using-the-web-reader)
    - [Connect to the Beurer OT30](#connect-to-the-beurer-ot30)
    - [What you can do](#what-you-can-do)
    - [Clock and settings](#clock-and-settings)
    - [Exporting your measurements](#exporting-your-measurements)
    - [Browser requirements](#browser-requirements)
    - [Languages](#languages)
    - [Privacy](#privacy)
  - [Compatible thermometers](#compatible-thermometers)
  - [Troubleshooting](#troubleshooting)
  - [Development](#development)
    - [Contributing translations](#contributing-translations)
    - [Reporting compatibility and contributing protocol information](#reporting-compatibility-and-contributing-protocol-information)
  - [Bluetooth protocol reference](#bluetooth-protocol-reference)
    - [GATT services and characteristics](#gatt-services-and-characteristics)
    - [Connection and measurement retrieval](#connection-and-measurement-retrieval)
    - [FFF1 – Temperature measurements](#fff1--temperature-measurements)
      - [Flags](#flags)
      - [IEEE-11073 FLOAT](#ieee-11073-float)
      - [Timestamp](#timestamp)
      - [Example packet (Celsius)](#example-packet-celsius)
      - [Example packet (Fahrenheit)](#example-packet-fahrenheit)
    - [FFF2 – Reported measurement count](#fff2--reported-measurement-count)
    - [FFF3 – Possible acknowledgement or transfer control](#fff3--possible-acknowledgement-or-transfer-control)
    - [FFF4 – Device settings](#fff4--device-settings)
    - [1805 / 2A2B – Current Time](#1805--2a2b--current-time)
    - [180F / 2A19 – Battery Level](#180f--2a19--battery-level)
    - [180A – Device Information Service](#180a--device-information-service)
    - [Pairing, advertising and connection lifetime](#pairing-advertising-and-connection-lifetime)
    - [Export examples for developers](#export-examples-for-developers)
  - [License](#license)

<!--TOC-->

## Using the web reader

The complete application is contained in [`index.html`](index.html). Open it via https://jsbergbau.github.io/beurer-ot30-bluetooth/. Alternatively, download the HTML file from this repository and open it locally (see [browser requirements](#browser-requirements)). There is no installation, account, subscription or software build required.

### Connect to the Beurer OT30

1. Enable Bluetooth on your computer or phone. Close any other app that might already be connected to the thermometer.
2. Switch on the Beurer OT30 by pressing its power button. Wait for the self-test to finish.
3. **Briefly press the power button a second time to enter the thermometer's measurement memory.** This is the mode used to transfer previously stored readings over Bluetooth. Merely switching the thermometer on is not enough for this workflow.
4. Click **Connect thermometer** on the website and select your OT30 in the browser's Bluetooth device picker.
5. If the browser or operating system asks for a PIN, enter the code displayed on the thermometer. A previously paired thermometer may not ask for it again.
6. Wait for the stored measurements to appear. The battery level, device clock and supported settings are also read automatically.

You can now disconnect the thermometer or wait for the connection to close automatically after one minute of Bluetooth inactivity. The downloaded readings remain visible even after disconnecting. Export them before reloading or closing the page.

For troubleshooting, see the *Memory* section of the [Beurer user manual](https://pim.beurer.com/images/attribut/791.06_OT30_2019-04-03_03_IM1_BEU.pdf#page=51).

### What you can do

- Retrieve stored basal temperature measurements via Bluetooth Low Energy (BLE), including their original measurement dates and times.
- Export a temperature history as CSV for Excel, LibreOffice Calc or another spreadsheet, or as JSON for further processing in open-source software.
- Read the device's battery level and internal clock.
- Synchronize the thermometer's clock with your computer or phone, with an optional time offset in whole hours.
- Change from Celsius to Fahrenheit and back, and enable or disable the measurement-complete beep.
- Access the vibration setting for compatible thermometers. The Beurer OT30 itself has no vibration motor; this setting is included for potentially compatible hardware such as the Ovy Bluetooth basal thermometer.
- Inspect the device information, Bluetooth services, characteristics and raw protocol traffic, and save a diagnostic log.

The OT30 has memory for up to 30 measurements according to Beurer. You do not need to keep the reader connected while taking a temperature. For ordinary use, take the measurement first, open the thermometer's memory and then retrieve the stored values.

This website is a thermometer reader and configuration utility, not a period tracker or a fertility calculator. It does not evaluate the symptothermal method, predict ovulation or identify fertile days. For natural family planning (NFP), fertility awareness or cycle tracking, use the exported temperatures with your existing method or appropriate software. The CSV and JSON files are generic exports; they are not advertised as a direct drip import format.

### Clock and settings

The clock display shows the last time read from the thermometer, not a continuously running copy of its clock. Reading the clock does not change it. Select a time offset if needed and explicitly click **Synchronize clock** to set it.

For example, if the local computer time is 20:00 and you select an offset of `+3 h`, synchronization sets the thermometer to 23:00. An offset of `0 h` uses the current local system time. The device clock has no time zone field in the protocol implemented here.

The settings controls are initialized from the thermometer. Changing a control writes the selected setting back to the device and reads it again for verification. A setting that cannot be read safely is not writable through this interface. The Celsius/Fahrenheit and signal-tone controls have been successfully tested on the Beurer OT30. The vibration control has not yet been tested on hardware that supports vibration.

### Exporting your measurements

The measurement table is ordered from newest to oldest and shows the date, time and temperature. Each temperature retains the unit specified by its own measurement packet; the current device setting is not used to reinterpret a historical value.

CSV contains four columns: date, time, temperature and temperature unit. With the English interface it uses commas as delimiters and a decimal point. With the German interface it uses semicolons and a decimal comma. Both use an ISO-style date (`YYYY-MM-DD`). JSON uses the same keys regardless of the interface language and represents the temperature as a number.


### Browser requirements

The page uses the Web Bluetooth API, not classic Bluetooth serial communication. A working Bluetooth Low Energy adapter, browser permission and a secure browser context are required.

| Platform | Browser guidance |
| --- | --- |
| Windows and macOS | Try Chrome or Edge with working Bluetooth support. |
| Linux | Chromium-based browsers may support Web Bluetooth depending on the distribution, browser configuration and Bluetooth stack. |
| Android | Use Chrome. |
| iPhone and iPad | Ordinary iOS/iPadOS browsers, including Safari and the usual Chrome installation, do not provide the native Web Bluetooth API needed by this page. |
| Firefox and Safari on desktop | Native Web Bluetooth is not generally available. Use a supported browser instead. |

Browser support is not the same as a successful device test. Even a browser that exposes `navigator.bluetooth` may be unable to connect because of an OS permission, adapter, pairing or driver problem. See the [Web Bluetooth API compatibility information on MDN](https://developer.mozilla.org/en-US/docs/Web/API/Web_Bluetooth_API) for current details.

The reader is a self-contained HTML file. You can download `index.html` and open it directly in Google Chrome. This has been tested and works without a web server, an internet connection or any additional software.

### Languages

The website automatically selects its language from the browser's preferred language (`navigator.language`), which normally reflects the browser or operating system settings. German (`de`, including `de-DE`, `de-AT` and `de-CH`) is available alongside English. English is the fallback for every language not yet translated.

Further translations can be added directly to `index.html` without adding separate files or modifying the Bluetooth implementation. See [Contributing translations](#contributing-translations).

### Privacy

All measurement processing and file generation take place locally in your browser. The Bluetooth connection goes directly to the thermometer. There is no backend, telemetry, account, third-party script or upload of temperature readings. An internet connection is only needed to obtain the hosted page; a downloaded copy can be used offline in a compatible browser.

The web reader does not save measurements in permanent browser storage. Save your exports locally via Download-Buttons if you want to keep them. As with other health-related records, take care when sharing CSV, JSON or diagnostic logs. The web server hosting the page may receive ordinary page-load requests, but is not involved in communicating with the thermometer.

## Compatible thermometers

The project currently targets the Beurer OT 30. A Bluetooth thermometer from another brand is not necessarily different hardware, and an identical Bluetooth service UUID alone is not proof of protocol compatibility.

| Thermometer / model | Status | Notes |
| --- | --- | --- |
| Beurer OT 30 BasalControl Smart | Tested | Stored measurement transfer, clock read/write, battery read, Celsius/Fahrenheit and signal-tone changes have been tested. |
| Joytech DMT-4751 | OEM model | The technical model of the Beurer OT30. Compatibility of separately branded units and their firmware revisions has not been tested independently. |
| Ovy Bluetooth basal thermometer OT34 | Potentially compatible | Candidate for further testing, not yet verified with this reader. |
| Ovy Bluetooth basal thermometer OT35 | Potentially compatible | Candidate for further testing, including vibration. It is not necessarily identical hardware to the OT30. |
| Other Joytech / Sejoy BLE thermometers, including DMT-4750 and DMT-4735B | Not verified | Some devices use similar UUIDs, but the roles and payloads of their characteristics can differ.  |

The OEM relationship is documented in [Joytech's declaration of conformity](https://www.beurer.com/web/we-dokumente/eukonformitaetserklaerungen/OT_30_EC_DoC_Joytech_20220322.pdf) and [the radio equipment certificate](https://www.beurer.com/web/we-dokumente/eukonformitaetserklaerungen/2014-53-EU_20181017.pdf), both of which identify the DMT-4751 and OT30 models. The DMT-4751 is also registered under FCC ID [`2AQVU0002`](https://fccid.io/2AQVU0002). These identifiers may help recognize other versions of the thermometer.

The [Ovy support documentation](https://ovysupport.zendesk.com/hc/de/articles/360011567437-Ich-besitze-ein-Bluetooth-Thermometer-Muss-ich-Ovy-Premium-trotzdem-abonnieren) lists both the OT34 and OT35. [Ovy documents vibration and sound settings](https://ovysupport.zendesk.com/hc/de/articles/360011564937-Wie-kann-ich-das-Tonsignal-oder-die-Vibration-einstellen) for its Bluetooth thermometer. The [ovolution compatibility list](https://ovolution.rocks/en/support/) includes the Beurer OT30 and the Ovy OT35. These are reasons to test the Ovy models, not proof that their complete Bluetooth protocols are identical.

If you own an Ovy thermometer, a different version of the Beurer OT30 or a Joytech DMT-4751 sold under another brand, please consider reporting the results of a test. You do not need to implement any code to find out which GATT characteristics your device exposes.

## Troubleshooting

**The thermometer is not listed in the Bluetooth device picker.** Make sure you entered measurement memory by pressing the on/off button briefly after the self-test. Bring the device close to the computer or phone and close any app already using it. In the reader's **Diagnostics** section you can enable **Show all devices in the Bluetooth picker** to discover a device with an unfamiliar broadcast name. This does not bypass the thermometer profile check.

**A PIN is requested.** Enter the PIN shown on the thermometer in the native Bluetooth pairing dialog. The website itself does not ask for, handle or store the PIN. The browser and operating system manage pairing and bonding.

**No new measurements arrive after clicking Get measurements.** The OT30 may transfer its history only once during a Bluetooth connection. Disconnect and reconnect, entering memory mode again if necessary. A repeat retrieval with no packets does not mean that the thermometer's memory has been erased.

**The battery percentage seems wrong.** The displayed percentage is the raw Battery Level reported by the thermometer, not a voltage measurement or an independently calibrated estimate. Abrupt changes in the reported percentage have been observed on an almost new OT30. It first had 100 %. Taking 3 measurements and reading it via Bluetooth, the battery on the second time 60 % and after the 3rd measurement 30 %. So the battery reporting behavior remains an open question; an unusually low reading alone does not establish that the battery has actually lost that much capacity.

**A switch is disabled.** The reader must first recognize and read a valid settings payload from FFF4. If the characteristic is unavailable, the payload has an unknown format or the thermometer is disconnected, the settings are disabled. The vibration switch on an OT30 does not make the device physically capable of vibrating.

**Some data is missing.** A transfer without a matching reported packet count is marked as unconfirmed. Invalid temperature packets are not exported as real measurements. A valid temperature with an absent or invalid timestamp is shown without a date and time. A diagnostic log can help identify the cause, but review it before posting it publicly.

## Development

The application is intentionally a single, self-contained HTML file using plain JavaScript and CSS. There are no package dependencies, tracking scripts, external fonts, bundlers or servers needed by the application. This also keeps it easy to inspect and use as a reference when writing a native BLE driver.

The implementation is divided into translation strings, Bluetooth identifiers and decoders, connection handling, one-shot measurement retrieval, device settings, and export functions. Start with `decodeMeasurement()`, `clockPacket()`, `decodeSettings()`, `settingPacket()` and `fetchMeasurements()` if you are interested in implementing the protocol elsewhere.

### Contributing translations

The `translations` object near the top of the JavaScript contains the `en` and `de` dictionaries. To add another language:

1. Use the English dictionary as a starting point and add a new key named after the lower-case primary language subtag (for example `fr`, `es` or `it`).
2. Translate the strings and keep message keys and function parameters intact. Some messages are functions because they contain a packet count or other value.
3. Test the page with that language selected in your browser. The first part of the preferred language tag is used, so `fr-FR` and `fr-CA` both select `fr`.
4. Check the connection status, controls, error messages and export labels, and make sure long strings fit on desktop and mobile screens.

Untranslated keys fall back to English. Currently the date and CSV formatting have specific German and default versions, so localization of separators or date conventions for a newly added language may need a small additional formatting change. JSON keys and raw BLE payload formats are language-independent and should remain unchanged.

### Reporting compatibility and contributing protocol information

Reports from owners of other basal thermometers are welcome, especially Ovy OT34, Ovy OT35, different Joytech DMT-4751 units and different OT30 firmware revisions. If you can test one of these, open an issue in the repository with:

- Retail brand, model number and, if available, the hardware and firmware revision.
- Browser, operating system and Bluetooth device name.
- Whether pairing, memory retrieval, unit changes and the sound or vibration controls work.
- The discovered GATT services and characteristic properties from **Diagnostics**.
- A small anonymized protocol trace from a reproducible test, if helpful.

The **Export log** button includes timestamps, raw read/write/receive traffic, device information and the GATT characteristic listing. It can contain your actual temperature measurements and identifiers unique to your device. Use intentionally generated sample measurements if possible, otherwise remove personal timestamps, temperatures, System ID, other unique identifiers and any pairing PIN before sharing. Do not upload unedited health records to public GitHub issues. A model name and firmware version are often enough to start an investigation.

Pull requests for protocol corrections, additional device support, translations, improvements to browser compatibility and automated tests are welcome. Describe which observations were reproduced on hardware and which were tested only with a simulated device. Keep unsupported devices clearly marked until real-world results are available.

## Bluetooth protocol reference

This section is intended for developers who want to implement OT30 support in their own software, including native Android or iOS applications, React Native apps such as drip, Python BLE clients, and other Web Bluetooth tools. It describes the GATT profile and byte formats currently understood by the reader. Unless noted otherwise, behavior refers to the tested Beurer OT30; the protocol has not been exhaustively verified on every firmware revision or compatible device.

The byte sequences below are constructed examples, not someone's personal temperature records. Hexadecimal values are written in wire order, and offsets start at zero.

### GATT services and characteristics

The OT30 uses a device-specific service (`FFF0`) for measurements and configuration, alongside several standard Bluetooth SIG services. Its FFF1 payload follows the format of the standard Health Thermometer Temperature Measurement characteristic, even though FFF1 is not the standard `2A1C` characteristic.

The following services and characteristic properties were discovered on an OT30:

| Service | Characteristic | Full characteristic UUID | Properties | Purpose |
| --- | --- | --- | --- | --- |
| FFF0 | FFF1 | `0000fff1-0000-1000-8000-00805f9b34fb` | Indicate | Stored temperature measurements |
| FFF0 | FFF2 | `0000fff2-0000-1000-8000-00805f9b34fb` | Indicate | Count of transmitted measurement packets |
| FFF0 | FFF3 | `0000fff3-0000-1000-8000-00805f9b34fb` | Write | Presumed transfer acknowledgement; semantics not fully established |
| FFF0 | FFF4 | `0000fff4-0000-1000-8000-00805f9b34fb` | Read, Write, Notify | Thermometer settings |
| 1805 | 2A2B | `00002a2b-0000-1000-8000-00805f9b34fb` | Read, Write, Notify | Current Time |
| 180F | 2A19 | `00002a19-0000-1000-8000-00805f9b34fb` | Read, Notify | Battery Level |
| 180A | 2A23 | `00002a23-0000-1000-8000-00805f9b34fb` | Read | System ID |
| 180A | 2A24 | `00002a24-0000-1000-8000-00805f9b34fb` | Read | Model Number String |
| 180A | 2A26 | `00002a26-0000-1000-8000-00805f9b34fb` | Read | Firmware Revision String |
| 180A | 2A27 | `00002a27-0000-1000-8000-00805f9b34fb` | Read | Hardware Revision String |
| 180A | 2A28 | `00002a28-0000-1000-8000-00805f9b34fb` | Read | Software Revision String |
| 180A | 2A29 | `00002a29-0000-1000-8000-00805f9b34fb` | Read | Manufacturer Name String |
| 180A | 2A50 | `00002a50-0000-1000-8000-00805f9b34fb` | Read | PnP ID |

Full service UUIDs:

| Service | UUID |
| --- | --- |
| OT30 thermometer service | `0000fff0-0000-1000-8000-00805f9b34fb` |
| Current Time Service | `00001805-0000-1000-8000-00805f9b34fb` |
| Battery Service | `0000180f-0000-1000-8000-00805f9b34fb` |
| Device Information Service | `0000180a-0000-1000-8000-00805f9b34fb` |

These are the exposed properties on the tested device. In particular, do not attempt a plain `readValue()` on FFF1 or FFF2 when they are indication-only. The Web Bluetooth method `startNotifications()` enables reception for both indications and notifications as appropriate for the characteristic.

The reader also requests permission for the standard Health Thermometer Service `1809` when selecting a device, but does not use it to receive OT30 measurements. The actual history retrieval takes place on FFF1 under FFF0.

### Connection and measurement retrieval

A working retrieval sequence is:

1. Put the thermometer into memory mode and establish the BLE GATT connection.
2. Discover the services and verify that FFF1–FFF4 are present under FFF0, with FFF1 supporting indications or notifications. The name alone is not sufficient to identify the profile.
3. Read Battery Level, Current Time and FFF4 settings where available. These reads are independent of the history transfer; a failed optional read should not prevent retrieval.
4. Register the value-change handler for FFF1, then subscribe to FFF1. The thermometer begins sending stored records as individual indications. There is no additional start command in the observed retrieval sequence.
5. Subscribe to FFF2 immediately afterwards, with its handler registered before enabling indications. On the tested OT30, a one-byte count arrived after the measurements.
6. Compare the number of FFF1 packets received with the FFF2 count. Stop the subscriptions after the transfer is complete or times out. Do not send an FFF3 command as part of this sequence.
7. Read the available Device Information characteristics for diagnostic purposes.


An important timing detail: FFF1 indications can arrive very soon after the subscription starts. Install the event handler before the call that enables indications rather than afterwards. FFF2 should be enabled promptly so the terminal count is not missed. The current reader follows the subscription ordering observed to work on an OT30. Whether count-first subscription is equally reliable is not yet established.

The implementation allows a short 350 ms quiet interval after the two packet counts agree. If no completion count arrives, or if the reported count does not match the received data, it waits up to five seconds without packets, with an overall collection deadline of 15 seconds after subscription setup. These are client-side timeouts, not protocol-defined constants. A GATT operation itself can still take longer due to pairing or platform behavior. A disconnected or incomplete transfer is not silently treated as a successful one.

The reader treats another request within the same connection as a new attempt to subscribe. This may produce no additional packets. Reconnecting and entering memory mode again is the known working way to request the history. Previously displayed readings are retained when a repeat request produces none. A complete new transfer containing valid readings replaces the displayed history; invalid or incomplete transfers from the same device may be merged with existing readings. Identical date/time, temperature and unit combinations are deduplicated in the visible list; the diagnostic log preserves the packet traffic. Records without timestamps are not deduplicated because they cannot be reliably identified.

### FFF1 – Temperature measurements

`0000fff1-0000-1000-8000-00805f9b34fb`

Each FFF1 indication contains one temperature measurement. The layout is consistent with the [Bluetooth SIG Health Thermometer Service specification](https://www.bluetooth.com/wp-content/uploads/Files/Specification/HTML/HTS_v1.0/out/en/index-en.html), including the use of an IEEE-11073 32-bit FLOAT, an optional date/time and an optional temperature type field.

| Offset | Size | Format | Meaning |
| --- | --- | --- | --- |
| 0 | 1 | uint8 | Flags |
| 1–3 | 3 | signed int24, little-endian | Temperature mantissa |
| 4 | 1 | signed int8 | Base-10 exponent |
| 5–11 | 7 | Date Time | Measurement timestamp, if flags bit 1 is set |
| 12 (or 5 if no timestamp) | 1 | uint8 | Temperature Type, if flags bit 2 is set |

#### Flags

| Bit | Mask | Value of 0 | Value of 1 |
| --- | --- | --- | --- |
| 0 | `0x01` | Celsius | Fahrenheit |
| 1 | `0x02` | No timestamp | Timestamp present |
| 2 | `0x04` | No type field | Type field present |
| 3–7 | `0xF8` | Reserved | Unknown / unsupported |

For example, `06` means a Celsius measurement with both optional fields. `07` means Fahrenheit with both fields. The OT30 records observed so far have the 13-byte format with flags `06`. The decoder also supports the corresponding shorter formats and the Fahrenheit flag in accordance with the standard format.

The required packet length is `5 + (timestamp present ? 7 : 0) + (type present ? 1 : 0)`. Packets with unknown flag bits or a mismatched length are rejected by the current reader. The optional Temperature Type byte is carried by the protocol, but the user interface does not use it to infer the actual measurement location. 

#### IEEE-11073 FLOAT

This is a decimal floating-point encoding, not an IEEE-754 single-precision binary float. Interpret the three low-order bytes as a signed 24-bit two's-complement integer and the final byte as a signed 8-bit exponent.

```text
temperature = mantissa × 10^exponent
```

For example, the bytes `3F 0E 00 FE` give a mantissa of `0x000E3F` = 3647 and an exponent of `0xFE` = −2, resulting in **36.47** degrees in the unit specified by the flags. 

The reader rejects reserved FLOAT mantissas (`0x7FFFFE`, `0x7FFFFF`, `0x800000`, `0x800001`, `0x800002`) rather than displaying them as measured temperatures. It also checks for non-finite results and rejects values outside a broad 25–50 °C equivalent sanity range. 

#### Timestamp

When present, the seven bytes of the date/time are:

| Relative offset | Size | Meaning |
| --- | --- | --- |
| 0–1 | 2 | Year, uint16 little-endian |
| 2 | 1 | Month (1–12) |
| 3 | 1 | Day of month |
| 4 | 1 | Hour (0–23) |
| 5 | 1 | Minute (0–59) |
| 6 | 1 | Second (0–59) |

No time zone or UTC offset accompanies the measurement. Read it as the thermometer's local calendar time at the moment of measurement. An implementation should validate the calendar date and not replace a missing timestamp with the time when the packet was downloaded.

#### Example packet (Celsius)

```text
06 3F 0E 00 FE E9 07 01 0F 06 1E 00 06
```

| Bytes | Interpretation |
| --- | --- |
| `06` | Celsius, timestamp and type present |
| `3F 0E 00` | Mantissa = 3647 |
| `FE` | Exponent = −2 |
| `E9 07` | Year = 2025 (`0x07E9`) |
| `01 0F` | January 15 |
| `06 1E 00` | 06:30:00 |
| `06` | Temperature Type byte |

Result: `36.47 °C`, measured at `2025-01-15T06:30:00` according to the device clock.

#### Example packet (Fahrenheit)

```text
07 84 26 00 FE E9 07 01 0F 06 1E 00 06
```

Here the unit flag is set, the mantissa is `0x002684` = 9860 and the exponent is −2. The decoded reading is `98.60 °F` at the same example timestamp. 

A small JavaScript decoder for the numeric part is shown below. The full decoder in `index.html` additionally validates length, status flags, special FLOAT values, the timestamp and the resulting temperature.

```js
function decodeTemperature(packet) {
  if (packet.length < 5) throw new Error('Short measurement');
  let mantissa = packet[1] | (packet[2] << 8) | (packet[3] << 16);
  if ([0x7ffffe, 0x7fffff, 0x800000, 0x800001, 0x800002].includes(mantissa)) {
    throw new Error('Reserved FLOAT value');
  }
  if (mantissa & 0x800000) mantissa -= 0x1000000;
  const exponent = packet[4] > 127 ? packet[4] - 256 : packet[4];
  return {
    temperature: mantissa * 10 ** exponent,
    unit: (packet[0] & 1) ? 'F' : 'C'
  };
}
```

### FFF2 – Reported measurement count

`0000fff2-0000-1000-8000-00805f9b34fb`

Observed payload: one unsigned byte. For example, `03` after three FFF1 packets indicates a reported count of three. A count of two was also observed after two packets. FFF2 is an indication on the tested device, not a directly readable memory counter.

The count is useful for checking the completeness of a received batch. It should not be confused with a measurement sequence number or a per-record storage index. It is not yet known whether it represents the complete physical memory, the number selected for a transfer, or the number actually sent in every situation. A full memory of 30 records and zero-record transfers have not been comprehensively tested.

### FFF3 – Possible acknowledgement or transfer control

`0000fff3-0000-1000-8000-00805f9b34fb`

This is a writable characteristic. The command investigated so far consists of a single byte:

```text
01
```

The write is accepted by the tested OT30, but its precise purpose remains unresolved. In one experiment, three measurements were received and the command was then sent. After a later reconnection, all three measurements could still be retrieved. In another attempt to start receiving again within the same connection after the write, no new measurement packets appeared. This could be the normal once-per-connection transfer behavior rather than an effect of FFF3.

There is no verified deletion or factory-reset command. The experiment does not establish that FFF3 permanently deletes readings, marks them as transferred, or changes the memory in a particular way. 
**The production web reader intentionally never writes to FFF3.** It is not needed to retrieve the stored values in the tested workflow. If you investigate it further, use only backed-up or intentionally generated test records and compare the memory before and after a new connection. Do not test arbitrary commands against health data that you need to keep.

### FFF4 – Device settings

`0000fff4-0000-1000-8000-00805f9b34fb`

Properties: Read, Write and Notify. The settings command has a two-byte format:

| Offset | Meaning | Encoding |
| --- | --- | --- |
| 0 | Temperature unit | `00` = Celsius, `01` = Fahrenheit |
| 1 | Alarm/feedback flags | Bit 0 (`0x01`) = vibration; bit 1 (`0x02`) = signal tone |

Switching the unit and turning the signal tone on and off have been successfully tested on the Beurer OT30. The vibration bit is implemented in the reader, but the OT30 has no vibration hardware and the effect of this bit on an Ovy OT34/OT35 is not confirmed. Higher bits have not been assigned a meaning and must not be overwritten blindly.

The following table shows the known combinations when all higher bits of byte 1 are zero. Rows with vibration enabled describe the proposed bit mapping, not a demonstration of physical vibration on an OT30.

| Payload | Unit | Signal tone | Vibration |
| --- | --- | --- | --- |
| `00 00` | °C | Off | Off |
| `00 01` | °C | Off | On |
| `00 02` | °C | On | Off |
| `00 03` | °C | On | On |
| `01 00` | °F | Off | Off |
| `01 01` | °F | Off | On |
| `01 02` | °F | On | Off |
| `01 03` | °F | On | On |

Use a read-modify-write operation rather than writing these examples unconditionally:

1. Read the current two-byte payload from FFF4.
2. Verify its length and that byte 0 contains a recognized unit (`00` or `01`). If this check fails, do not write.
3. Copy the complete payload. Modify only the selected unit byte or the selected alarm bit. Preserve the remaining bits, including any unknown bits.
4. Write the new payload to FFF4, using a write with response where supported.
5. Read FFF4 again. Compare the selected setting with the requested value and report a mismatch if the device did not confirm the change.

For instance, given `00 82`, enabling vibration would produce `00 83` while leaving bit 7 and the sound setting unchanged. Disabling the sound in `00 83` would produce `00 81`. These are illustrative bitmask examples; `0x80` itself has no known meaning here.

```js
// data is a copy of the last recognized two-byte FFF4 payload.
const mask = 0x02; // 0x01 for vibration, 0x02 for sound
const next = data.slice();
next[1] = enabled ? next[1] | mask : next[1] & ~mask;
```

The web reader uses a readback operation rather than a standing FFF4 notification subscription. Whether settings are retained after all power cycles, what the reserved bits mean, and whether a unit change affects the encoding of measurements already in memory are still open questions. Always decode the temperature unit from each FFF1 packet, independently of the current FFF4 setting.

### 1805 / 2A2B – Current Time

Service: `00001805-0000-1000-8000-00805f9b34fb`

Characteristic: `00002a2b-0000-1000-8000-00805f9b34fb`

The thermometer exposes the standard [Current Time characteristic](https://www.bluetooth.com/wp-content/uploads/Files/Specification/HTML/CTS_v1.0/out/en/index-en.html), which can be read and written. Both reading and setting the device clock have been tested successfully. The payload is ten bytes long, starting with the same seven-byte Date Time structure used in the measurement timestamp:

| Offset | Size | Meaning |
| --- | --- | --- |
| 0–1 | 2 | Year, uint16 little-endian |
| 2 | 1 | Month |
| 3 | 1 | Day of month |
| 4 | 1 | Hour |
| 5 | 1 | Minute |
| 6 | 1 | Second |
| 7 | 1 | Day of week (Monday = 1, Sunday = 7; 0 = unknown) |
| 8 | 1 | Fractions256 (fractional seconds in 1/256 second) |
| 9 | 1 | Adjust Reason bit field |

For synchronization the current implementation sends `00` for Fractions256 and `01` for Adjust Reason (manual time update), and calculates the weekday for the date being written. The first seven bytes are used to display the clock. The other fields are still present in the raw diagnostic readback.

Example: set the local date and time to Wednesday, January 15, 2025, at 06:30:00:

```text
E9 07 01 0F 06 1E 00 03 00 01
```

A clock synchronization is a deliberate user action. Merely connecting must not silently set the thermometer's clock. Once written, the reader attempts to read it back; elapsed seconds can differ because time continues to run on the device.

The time offset selector in the website is a client-side addition to the local wall clock, expressed in hours from −12 to +14. It is not written as a separate time zone attribute. The web reader does not apply the offset or daylight-saving adjustments retroactively to readings it has already collected. The behavior of stored measurement timestamps after a clock change, particularly after a clock adjustment backwards, has not been exhaustively tested.

### 180F / 2A19 – Battery Level

Service: `0000180f-0000-1000-8000-00805f9b34fb`

Characteristic: `00002a19-0000-1000-8000-00805f9b34fb`

The expected wire format is one unsigned byte with a value between 0 and 100. For instance, `3C` (hexadecimal) is 60 percent. The website reads it automatically after connection and shows it as a percentage; the original byte is retained in the diagnostic log. Values outside 0–100 or payloads of another length are rejected as not conforming to the expected Battery Level format.

Although the read operation and decoding are established, the quality of the thermometer's internal battery estimate is not. Reports have fallen from 100% to 60% and then 30% during testing of a new thermometer with a CR2032 cell. That is not conclusive evidence of discharge at that rate. The voltage-to-percentage algorithm, measurement conditions and possible load dependency are unknown. There is no verified battery-voltage characteristic in this profile.

### 180A – Device Information Service

The available Device Information characteristics are read for diagnostics. Manufacturer, model and revision characteristics are decoded as text. System ID and PnP ID are retained as raw hexadecimal fields; no claim is made about interpreting manufacturer-specific portions of those identifiers. The full standard characteristic list is maintained in the [Bluetooth SIG Assigned Numbers](https://www.bluetooth.com/wp-content/uploads/Files/Specification/HTML/Assigned_Numbers/out/en/index-en.html).

The revision strings are particularly useful when comparing OT30, DMT-4751 and possible Ovy models. Firmware may differ between retail brands or even between devices sold under the same model name.

### Pairing, advertising and connection lifetime

The browser requests user permission to select the peripheral. By default, the device picker filters by the FFF0 service or name prefixes for OT30, OT 30, Beurer OT, Ovy OT, OT34, OT35 and DMT-4751. The optional broader filter in Diagnostics permits discovery of other advertised names, but does not make an arbitrary device compatible with the reader.

A PIN displayed during pairing is handled by the browser/operating system Bluetooth stack. A previous successful pairing can allow later connections without prompting for another PIN. The webpage does not implement a separate authentication exchange or store a pairing PIN. The exact bonding and encryption requirements of every characteristic and firmware version have not been mapped.

The 60-second inactivity disconnect is implemented by the browser client, not a Bluetooth command for powering off the thermometer. It is armed after a completed Bluetooth operation and suspended during active operations. Exporting the readings does not require the BLE connection. Whether and how quickly the thermometer powers down after a central disconnect is left to its firmware.

### Export examples for developers

English CSV (`UTF-8`, with BOM and CRLF line endings):

```csv
"Date","Time","Temperature","Temperature unit"
"2025-01-15","06:30:00","36.47","°C"
```

German CSV uses `;` and a decimal comma:

```csv
"Datum";"Uhrzeit";"Temperatur";"Temperatureinheit"
"2025-01-15";"06:30:00";"36,47";"°C"
```

The JSON export uses a name reported by the connected device and an array of measurements:

```json
{
  "device": "OT30",
  "measurements": [
    {
      "measuredAt": "2025-01-15T06:30:00",
      "temperature": 36.47,
      "unit": "°C"
    }
  ]
}
```

`measuredAt` is a local date/time string without an offset or `Z` suffix, or `null` when the timestamp is absent or invalid. `temperature` is a JSON number; insignificant trailing zeroes are not retained by JSON. `unit` is `°C` or `°F`. Code consuming the export must account for the per-record unit and the absence of a time zone. The name and timestamp are not guaranteed to be unique identifiers for a device and measurement.

## License

This project is released under the GNU General Public License, version 3 only (`GPL-3.0-only`). See [LICENSE](LICENSE) for the full text. 

This is an independent community project, not an official product of Beurer, Joytech or Ovy. Product and app names are used to identify compatible hardware and related software.
