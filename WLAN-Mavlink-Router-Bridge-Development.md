Notes on ESP82xx WLAN bridging for Drones. 

## Current setup
- ESP32-WROOM-32U-N4 - https://jlcpcb.com/partdetail/EspressifSystems-ESP32_WROOM_32UN4/C328062
- Trace / Impedance matched UART routing for over 1 Megabaud with no errors
- u.FL to WLAN module
- Panduit PLT.6SM strain relief to RG158 coax
- Mobile Mark PSKN3-24/55S 802.11 a/b/g/n WLAN antennas
- Multiple WAN Radios (off-topic)
- JST-GH Pixhawk2 / Dronecode / Ardupilot Telemetry port - https://jlcpcb.com/partdetail/Jst_SalesAmerica-SM06B_GHS_TB_LF_SN/C133065
   - See also BM06 Pixhawk Standard Telemetry Port Pinout: https://raw.githubusercontent.com/pixhawk/Pixhawk-Standards/master/DS-009%20Pixhawk%20Connector%20Standard.pdf and repo root - https://github.com/pixhawk/Pixhawk-Standards/blob/master/DS-009%20Pixhawk%20Connector%20Standard.pdf
   - 5V power and 3.3v TTL UART interface
   - Source up to 6S battery and onboard 5A Powersupply


## Next Revision
- Switch to ESP32-S3-WROOM-1U-N16 - https://jlcpcb.com/partdetail/3401550-ESP32_S3_WROOM_1UN16/C2980298
- USB Power 
- 5V Power input from Telemetry port
- 2-4S Power 
- USB for local bridging
