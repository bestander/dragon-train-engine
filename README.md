# DragonRail PWM Controller (Xiao ESP32‑C6 + ESPHome)

This project drives a DragonRail locomotive using a Seeed XIAO ESP32‑C6 and ESPHome.
Model reference: https://www.printables.com/model/346667-f7-locomotive-dragon-railway

## Overview
- Board: Seeed XIAO ESP32‑C6
- Firmware: ESPHome configuration in `xiao-esp32c6-pwm.yaml`
- Control: Home Assistant entities
  - Motor Power (switch)
  - Motor Speed (0–100% number/slider)
- PWM: LEDC at 1 kHz on D0 (GPIO0)

## Hardware
- Motor driver: https://www.amazon.com/dp/B07NWD8W26?ref_=ppx_hzsearch_conn_dt_b_fed_asin_title_2&th=1
- Motor: https://www.amazon.com/dp/B0DK77J793?ref_=ppx_hzsearch_conn_dt_b_fed_asin_title_1&th=1

Notes:
- The driver takes the PWM signal from XIAO D0 (GPIO0) as the speed control/enable input.
- Ensure the driver you use matches the motor’s voltage/current requirements.

### Your setup (clarified)
- Motor: 6V N20, ~1000 RPM
- Driver: DC 5–36V, 15A (max 30A) dual high‑power MOSFET trigger module (low‑side switch)
- Control: 3.3V logic from XIAO works for most versions of this module (IN pin). If your board requires higher gate voltage, add a 3.3V→5V level shifter.

## Safety & Wiring
- Do NOT power a motor directly from the GPIO pin.
- Use a suitable motor driver or MOSFET with flyback diode.
- Connect XIAO D0 (GPIO0) to the driver’s PWM/EN input.
- Provide appropriate external power for the motor per your driver specs.
- Powering: The XIAO ESP32‑C6 and the motor driver can share the same 5V power bank. Feed 5V from the bank to both the driver (VIN/5V) and the XIAO (USB/5V), and connect grounds together (common GND). Make sure the bank can supply the motor’s peak current.

### Wiring map (for the listed MOSFET trigger module)
- Power bank 5V → driver VIN(+)
- Power bank GND → driver GND(–) and XIAO GND (common ground)
- Motor + lead → power bank 5V (or external 6V supply if you need full speed)
- Motor – lead → driver OUT(–) for the channel you’re using
- XIAO `D0 (GPIO0)` → driver `IN` for that channel (PWM signal)

Notes:
- This module is a low‑side switch; PWM works by switching the ground side of the motor.
- If the module version is active‑low on `IN`, either invert in hardware or set `inverted: true` on the ESPHome LEDC output.
- A 6V motor running from a 5V bank will run slightly slower/with less torque; use a regulated 6V source if you need full performance.

### PWM frequency guidance
- Start with 1 kHz (default here). Many simple MOSFET trigger boards accept PWM up to a few kHz.
- If you hear audible whine, try 500–2 kHz; if the driver gets warm, reduce frequency.

## Files
- `xiao-esp32c6-pwm.yaml` – ESPHome device config (board, PWM, entities)
- `secrets.yaml` – Wi‑Fi, API, and OTA credentials (not committed)

## Quick Start
1. Install ESPHome into the workspace venv (already set up here).
2. Set your Wi‑Fi and keys in `secrets.yaml`.
3. First flash over USB, later OTA.

### Build/Flash
From the project folder:

```bash
.venv/bin/esphome run xiao-esp32c6-pwm.yaml
```

ESPHome will compile and flash (auto‑detecting the USB port). After the device joins Wi‑Fi, you can update OTA with the same command.

### Home Assistant Integration
- In Home Assistant, go to Settings → Devices & Services → Add Integration → ESPHome.
- Enter the host `xiao-esp32c6-pwm.local` (or the device IP).
- When prompted, provide the API key from `secrets.yaml`.

You’ll get two controls:
- Motor Power (switch) – turns the motor on/off
- Motor Speed (number/slider) – sets duty cycle 0–100%

## Customization
- Change PWM pin: edit `pin: GPIO0` under the `output:` section.
- Change PWM frequency: adjust `frequency: 1000 Hz`.
- Rename entities: edit their `name:` fields.

## Troubleshooting
- Logs: `.venv/bin/esphome logs xiao-esp32c6-pwm.yaml`
- If USB isn’t auto‑found, specify `--device /dev/cu.usbmodemXXXXX`.
- If discovery fails in HA, add ESPHome integration manually with the device hostname/IP.
