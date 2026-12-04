# Arduino Oscilloscope (SH1106 OLED)

A compact single-channel digital oscilloscope built on an **Arduino Uno / Nano (ATmega328P, 16 MHz)** with a **128×64 SH1106 OLED**. It shows the waveform, voltage, frequency, duty cycle, and an FFT spectrum, and remembers its settings between power-ups. The splash screen reads **MVIII – KFS-HIET**.

## Features

- 8 vertical ranges: 50 V, 20 V, 10 V, 5 V, 2 V, 1 V, 0.5 V, 0.2 V
- AC / DC coupling (AC range is centered, ± half of full scale)
- 22 time bases from **200 ms/div** down to **1.56 µs/div**
  - 200 ms – 200 µs/div: real-time sampling
  - 100 µs, 50 µs, 81 µs, 41 µs, 20 µs/div: fast ADC with 2× / 4× zoom
  - 156 µs – 1.56 µs/div: equivalent-time sampling (repetitive signals only)
- Rising / falling edge trigger with "unSync" indication
- Readouts: average voltage (DC) or RMS (AC), frequency, duty cycle
- FFT mode (64 bins) with a frequency axis
- Hold (freeze) and AC zero-offset calibration
- Built-in 1 kHz, 50 % calibration pulse on D10
- Settings stored in EEPROM 5 s after the last button press

## Hardware

| Part | Notes |
|---|---|
| Arduino Uno / Nano (ATmega328P) | Register-level code, other chips will not work |
| SH1106 128×64 I²C OLED | Address `0x3C`, SDA = A4, SCL = A5 |
| 4 push buttons + 1 switch | Wired to GND, internal pull-ups used |
| Input network | Resistors on D4, A2, A3 (see below) |
| Trigger filter | RC low-pass from D3 to D6 (AIN0), needed for equivalent-time ranges |

### Pin map

| Pin | Function |
|---|---|
| A0 | Signal input (through the input network) |
| D3 | PWM trigger level (filter to DC, feed D6) |
| D4 | 12 kΩ, 1/10 attenuator control (Hi-Z = off, LOW = on) |
| D6 | Analog comparator reference (trigger level) |
| D7 | AC/DC switch (LOW = AC) |
| D8 | SELECT button |
| D9 | UP button |
| D10 | 1 kHz calibration pulse output |
| D11 | HOLD button |
| D12 | DOWN button |
| D13 | Activity LED |
| A2 (D16) | 820 kΩ AC offset, low ranges |
| A3 (D17) | 82 kΩ AC offset, high ranges |

> The attenuator / offset resistor network is not included in the sketch. The sensitivity constants (`lsb5V`, `lsb50V`, `lsb5Vac`, `lsb50Vac`) match the original design the code is based on. If your resistor values differ, recalibrate them (see Calibration).

## Libraries

Install with the Arduino Library Manager unless noted:

- `Adafruit GFX Library`
- `Adafruit_SH1106` by wonho-maker, install from <https://github.com/wonho-maker/Adafruit_SH1106>
- `fix_fft` (fixed-point FFT), install manually as a ZIP
- `Wire`, `EEPROM` (bundled with the Arduino core)

## Build and upload

1. Open `arduino_oscilloscope.ino` in the Arduino IDE.
2. Select **Arduino Uno** (or **Nano**) and the correct port.
3. Upload.

RAM is very tight (waveform buffer + OLED buffer). Avoid adding large global arrays.

## Controls

**SELECT** cycles through four menu items; the selected one is underlined (or highlighted for the mode label). **UP / DOWN** change it.

| Selected item | UP | DOWN |
|---|---|---|
| Vertical range (left) | next higher range | next lower range |
| Time base (center) | slower → faster `hRange+1` (shorter time/div) | longer time/div |
| Trigger edge (arrow) | rising ↑ | falling ↓ |
| Mode label (`DC`/`AC`) | toggle FFT mode | toggle FFT mode |

**HOLD** freezes the display. While held in AC mode, pressing **SELECT** stores the current average as the zero offset for the active range (AC zero calibration).

## Calibration

1. **Time base:** connect D10 to the input. In 1 ms/div or 500 µs/div the display should show about **1.00 kHz**, 50 % duty.
2. **DC gain:** apply a known DC voltage and adjust `lsb5V` / `lsb50V` until the `av` readout matches a multimeter.
3. **AC gain:** apply a known AC signal and adjust `lsb5Vac` / `lsb50Vac` until `rm` matches.
4. **AC zero:** short the input to ground, switch to AC, press HOLD, then SELECT. The offset is saved to EEPROM.


## Known limitations

- Equivalent-time ranges only work for repetitive signals and require the D3 → D6 trigger filter.
- Maximum real-time sample rate is about 308 kS/s (ADC prescaler 4 is above the ADC's official spec; this is intentional for speed).
- Input protection and the real input resistor network are your responsibility. Do not measure mains voltage with this device.
- Single channel only.

Based on the open-source Arduino oscilloscope design that uses an SH1106 OLED and `fix_fft`. Adapted by the project author (splash: MVIII / KFS-HIET). Add your preferred license here.
