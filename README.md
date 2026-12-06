<div align="center">

# IronBCI-16

**16 channels of EEG, no cables**

Open-source wireless BCI · 2 × TI ADS1299 · STM32WB55 · Bluetooth LE 5 · EEG, EMG, ECG, EOG

[Docs](https://docs.pieeg.com/hardware/devices/ironbci-16) · [Store](https://pieeg.com/store/ironbci-16) · [Kickstarter](https://www.kickstarter.com/projects/42415505/pieeg-xr-neural-face-interface-for-spatial-computing) · [PiEEG Cloud](https://pieeg.com/cloud) · [Discord](https://discord.gg/5Ps24p47)

<img src="https://raw.githubusercontent.com/pieeg-club/PiEEG-docs/main/public/images/hardware/2026/14/ironbci16_board_photo.webp" alt="IronBCI-16 two-board stack" width="480">

</div>

> [!WARNING]
> IronBCI-16 is **not a medical device**. It is for research, education and engineering. Power it **from a 5 V power bank or battery only**, never from the mains, and read the [safety page](https://docs.pieeg.com/hardware/devices/ironbci-16/safety) before the first recording.

## At a glance

| | |
|---|---|
| **Channels** | 16 biosignal inputs, plus reference and bias |
| **Converters** | 2 × TI ADS1299, 24-bit, 8 channels each |
| **Sample rate** | 250 SPS per channel |
| **Noise** | About 1 µVpp |
| **Signals** | EEG, EMG, ECG, EOG |
| **Wireless** | Bluetooth LE 5, STM32WB55, advertises as `IRONBCI_16` |
| **Electrodes** | Dry or wet Ag/AgCl, 2.54 mm right-angle headers |
| **Extras** | LSM6DS3 accelerometer + gyroscope, UART, I²C and SWD headers |
| **Power** | 5 V on Micro-USB from a power bank, isolated DC-DC on the input |
| **Size** | Ø 50 mm, two stacked boards |

<img src="https://raw.githubusercontent.com/pieeg-club/PiEEG-docs/main/public/images/hardware/2026/14/ironbci16_key_features.webp" alt="IronBCI-16 key features" width="600">

## The board

![What's on the IronBCI-16 board](https://raw.githubusercontent.com/pieeg-club/PiEEG-docs/main/public/images/hardware/2026/14/ironbci16_overview.webp)

Two round boards on M2 standoffs: the **ADC board** (2 × ADS1299, electrode headers) at the bottom and the **MCU board** (STM32WB55, Bluetooth, Micro-USB power) on top. A rotatable 3D model is in the [docs](https://docs.pieeg.com/hardware/devices/ironbci-16).

```text
[ Electrodes ] ──> [ 2 × ADS1299 ] ──SPI──> [ STM32WB55 ] ──BLE 5──> [ PiEEG Cloud / JS SDK / Python ]
 (dry or gel)        16 channels               2 samples per             browser, phone or PC
                     24-bit, 250 SPS           192-byte notification
```

## Electrodes

![IronBCI-16 electrode connections](https://raw.githubusercontent.com/pieeg-club/PiEEG-docs/main/public/images/hardware/2026/14/ironbci16_electrodes.webp)

| Header | Pins (top view) | Chip |
|---|---|---|
| 10-pin, top edge | E1 … E8, BIAS, REF (left to right) | ADS1299 #1 |
| 8-pin, left edge | E16 … E9 (top to bottom) | ADS1299 #2 |

REF goes on the left ear and BIAS on the right ear; both are shared by all 16 channels. Suggested 10-20 sites: E1–E8 = Fp1, Fp2, C3, C4, P7, P8, O1, O2 · E9–E16 = F7, F8, F3, F4, T7, T8, P3, P4.

## Quick start

1. **Charge** a 5 V power bank (never record while it charges).
2. **Connect** the electrodes and the two ear clips.
3. **Power on**: plug the power bank into Micro-USB. The board advertises as `IRONBCI_16`.
4. **Open [PiEEG Cloud](https://pieeg.com/cloud)** in Chrome or Edge, choose IronBCI-16 and pick `IRONBCI_16`. No pairing, no install.

## Python SDK

In [`python_SDK`](python_SDK), Windows, macOS or Linux, Python 3.8+.

```bash
pip install bleak numpy pyqtgraph PyQt5 openpyxl

python Graph.py                                   # fast live plot of 16 channels
python Graph.py --csv eeg.csv --window 5          # plot and log to CSV
python Save_Data.py --samples 2500 --out session1.xlsx
python Save_Data.py --address XX:XX:XX:XX:XX:XX   # skip the scan
```

> [!NOTE]
> Only one app can hold the Bluetooth link at a time. Disconnect the browser before running a script. PiEEG Server does not list IronBCI-16 yet; use PiEEG Cloud, the JavaScript SDK or this Python SDK.

## JavaScript SDK

```html
<script src="https://cdn.jsdelivr.net/gh/pieeg-club/PiEEG-server@main/pieeg.js"></script>
<script>
  const eeg = new PiEEG();
  document.getElementById('connect').addEventListener('click', async () => {
    await eeg.connectBLE({ device: 'ironbci-16' });
    eeg.onData((channels, timestamp) => { /* 16 values in µV */ });
  });
</script>
```

## Bluetooth protocol

| Item | Value |
|---|---|
| Name | `IRONBCI_16` |
| Service | `0000fe40-cc7a-482a-984a-7f2ed5b3e58f` |
| Notify (data) | `0000fe42-8e22-4541-9d4c-21edae82ed19` |
| Pairing | none |

Each notification is **192 bytes** = 2 samples × 16 channels × 3 bytes, channel 1 first, 24-bit two's complement, MSB first:

```python
code = (b0 << 16) | (b1 << 8) | b2
if code & 0x800000: code -= 1 << 24
uV = code * 4.5 / 2**23 * 1e6        # 0.536 µV per count, gain 1
```

## Datasets

Real recordings over Bluetooth in [`datasets`](datasets): `timestamp` plus `ch1`…`ch16` in µV.

| File | What it is |
|---|---|
| [`Chewing_Blinking.csv`](datasets/Chewing_Blinking.csv) | Chewing (EMG bursts) and blinking (front channels) |
| [`eyes_open.csv`](datasets/eyes_open.csv) | Resting EEG, eyes open |

![Chewing and blinking, 16 channels](https://raw.githubusercontent.com/pieeg-club/PiEEG-docs/main/public/images/hardware/2026/14/ironbci16_wireless_data.webp)

![Resting EEG, eyes open](https://raw.githubusercontent.com/pieeg-club/PiEEG-docs/main/public/images/hardware/2026/14/ironbci16_eyes_open.webp)

> [!NOTE]
> The boards sample at 250 SPS, but the timestamps in these files give about 87 samples per second because the Bluetooth host dropped packets. Use the timestamps, not a fixed 250 SPS, when you filter or compute spectra.

## Firmware

A ready-to-flash `.hex` for the STM32WB55 is in [`Framework`](Framework). Flash it with an ST-LINK on the SWD header (RST, SWDIO, GND, SWCLK) using STM32CubeProgrammer.

## Dimensions

<img src="https://raw.githubusercontent.com/pieeg-club/PiEEG-docs/main/public/images/hardware/2026/14/ironbci16_dimensions.webp" alt="IronBCI-16 dimensions" width="500">

Ø 50.1 mm round boards · 4 × Ø 3.0 mm mounting holes on a 33.2 × 29.9 mm pattern.

## Documentation

- **Docs:** [docs.pieeg.com/hardware/devices/ironbci-16](https://docs.pieeg.com/hardware/devices/ironbci-16): setup, pinout, software, specification, troubleshooting, safety
- **PDFs:** datasheet, mechanical drawing, PCB specification, pinout guide, quick start and Bluetooth/software guide on the [store page](https://pieeg.com/store/ironbci-16)

## Get IronBCI-16

IronBCI-16 is offered as the **IronBCI-16 Pro** reward in the [PiEEG XR Kickstarter campaign](https://www.kickstarter.com/projects/42415505/pieeg-xr-neural-face-interface-for-spatial-computing).

## Safety

> [!CAUTION]
> Power only from a 5 V battery or power bank. Never connect the device to mains power, a wall charger or a mains-powered computer while electrodes are on a person. Not certified for diagnosis or treatment. Read the [liability](https://pieeg.com/liability/) notice.

## Contacts

- Website: [pieeg.com](https://pieeg.com)
- Email: [pieeg@pieeg.com](mailto:pieeg@pieeg.com)
- Discord: [discord.gg/5Ps24p47](https://discord.gg/5Ps24p47)
