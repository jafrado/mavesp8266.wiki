Notes on ESP82xx WLAN bridging for Drones. I build drones in my free time - from heavy lift to fpv racer. I'm a PX4 poweruser so
I built my own hardware to fill a gap for what is commercially available. I haven't decided to sell these yet, but looking for
devs to test/refine and fly!

# Supported Platforms

The below list is hardware which has been used for testing or in flight.
This is not an exhaustive list but rather baselines which have been used with great success.

## ESP8266 Dev Setup (for firmware development and flight) - Stable 
- Amazon [Dev Adapter](https://www.amazon.com/gp/product/B07Q17XJ36/)
- [ESP-01](https://www.amazon.com/gp/product/B08QF24GZZ/)

## ESP32 WROOM Dev Setup (for firmware development)
- [PlatformIO Support](https://docs.platformio.org/en/latest/boards/espressif32/esp32dev.html)
- Amazon [Module Adapter](https://www.amazon.com/Development-Precision-Fixture-ESP-WROOM-32-Minimum/dp/B08K2JKNRK/)
- [ESP32-WROOM-32U-N4](https://jlcpcb.com/partdetail/EspressifSystems-ESP32_WROOM_32UN4/C328062) or equivalent

## Maverick Router ESP32 WROOM setup (Flight Hardware) - Stable
- [ESP32-WROOM-32U-N4](https://jlcpcb.com/partdetail/EspressifSystems-ESP32_WROOM_32UN4/C328062)
- Trace / Impedance matched UART routing for over 1 Megabaud with no errors
- u.FL to WLAN module
- Panduit PLT.6SM strain relief to RG158 coax
- Mobile Mark PSKN3-24/55S 802.11 a/b/g/n WLAN antennas
- Multiple WAN Radios (off-topic)
- [JST-GH](https://jlcpcb.com/partdetail/Jst_SalesAmerica-SM06B_GHS_TB_LF_SN/C133065) Pixhawk2 / Dronecode / Ardupilot Telemetry port
   - See also [BM06 Pixhawk Standard Telemetry Port Pinout](https://raw.githubusercontent.com/pixhawk/Pixhawk-Standards/master/DS-009%20Pixhawk%20Connector%20Standard.pdf) and [repo root](https://github.com/pixhawk/Pixhawk-Standards/)
   - 5V power and 3.3v TTL UART interface
   - Source up to 6S battery and onboard 5A Powersupply


## ESP32-S3-DevKitM-1 (for firmware development) - In progress
- [PlaformIO Support](https://docs.platformio.org/en/latest/boards/espressif32/esp32-s3-devkitc-1.html)
- [ESP32-S3-DEVKITC-1](https://au.mouser.com/ProductDetail/356-ESP32S3DEVKTM1N8)

## Goose ESP32-S3 Next Revision (Flight Hardware) - In Progress
- All of original board and ...
  - Migrate to [ESP32-S3-WROOM-1U-N16](https://jlcpcb.com/partdetail/3401550-ESP32_S3_WROOM_1UN16/C2980298)
    - [Datasheet](https://www.espressif.com/sites/default/files/documentation/esp32-s3-wroom-1_wroom-1u_datasheet_en.pdf)
    - [Technical Reference Manual (TRM)](https://www.espressif.com/sites/default/files/documentation/esp32-s3_technical_reference_manual_en.pdf)
- USB Power and IO
- LORA E5 Standard (STM32WL
- 5V Power input from Telemetry port
- 2-4S Lipo Battery Power 
- USB for local bridging
- Extend [PlatformIO S3 support](https://docs.platformio.org/en/latest/boards/espressif32/esp32-s3-devkitc-1.html) for 8MB PSRAM, 16MB FLASH

