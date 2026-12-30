# Industrial Semiconductor Pin-to-Pin Cross-Reference, Suffix Decoder & Lab IQC Handbook

Open hardware & procurement engineering reference maintained by **[KEYLINKS TECH (Shenzhen Keylinks Technology Co., Ltd.)](https://keylinks-tech.com/)** — covering verified Pin-to-Pin IC replacements, ordering-code suffix traps, schematic migration caveats, and **IDEA-STD-1010B** optical / 2D X-Ray / acid-decapsulation anti-counterfeit inspection standards.

- **Global Component Catalog (5,000+ Stocked Industrial ICs)**: https://keylinks-tech.com/parts/
- **Engineering Application Notes Hub (EN)**: https://keylinks-tech.com/news.html
- **Портал для инженеров и ОМТС (RU — Каталог ЭКБ и техзаметки)**: https://keylinks-tech.com/ru/
- **工程技术专栏与现货目录 (ZH)**: https://keylinks-tech.com/zh/news.html
- **4-Stage Anti-Counterfeit QC Lab (200x Microscopy · 2D X-Ray · Decap)**: https://keylinks-tech.com/quality.html

---

## 1. Quick Pin-to-Pin & Suffix-Trap Reference Matrix

*(Machine-readable dataset available in [`ic-cross-reference-matrix.csv`](./ic-cross-reference-matrix.csv))*

| Domain | Primary MPN | Verified Alternative / Sibling | Package | Critical Hardware & Procurement Caveat |
| :--- | :--- | :--- | :--- | :--- |
| **Cortex-M3/M4 MCU** | `STM32F103C8T6` | `GD32F103C8T6`, `GD32E103CBT6` | LQFP-48 | P2P footprint; zero-wait Flash shifts software delay loops & SPI timing |
| **Cortex-M4F MCU** | `STM32F407VET6` | `GD32F407VET6`, `CH32V307VCT6` | LQFP-100 | Check PHY RMII 50 MHz clock slew & `VCAP_1/VCAP_2` 2.2 uF MLCC ESR |
| **Digital Power MCU** | `STM32G474CBT6` | *(Never sub `STM32G473` in LLC/PFC!)* | LQFP-48 | Only `G474/G484` includes 184 ps `HRTIM v2`; `G473` omits HRTIM |
| **Digital Isolator** | `ADUM1401BRWZ` | `ISO7741FDWR`, `NSI8241W0-DSWR` | SOIC-16W | Match default fail-safe output state (`F` / `0` = Low, blank / `1` = High) |
| **10/100M Ethernet PHY** | `LAN8720A-CP-TR` | `DP83848IVVX/NOPB`, `YT8512C` | QFN-24 / LQFP-48 | Current-mode (`CT -> 3.3V`) vs. Voltage-mode (`CT -> 0.1uF -> GND`)! |
| **Gigabit RGMII PHY** | `RTL8211FI-CG` | `YT8531SH-CA`, `DP83867IRRGZR` | QFN-40 | Match 2 ns `RGMII-ID` internal TX/RX skew via extended MDIO `0xA003` |
| **Zero-Drift Op-Amp** | `OPA2333AIDR` | `OPA2188AIDR`, `TP5552-SR`, `SGM8552XS8G/TR` | SOIC-8 | Chopper 1.8V–5.5V rail (`OPA2333/TP5552`) vs. 36V HV rail (`OPA2188`) |
| **USB-UART Bridge** | `FT232RL-REEL` | `FT232RNL-REEL`, `CP2102N-A02-GQFN28R`, `CH343GTR` | SSOP-28 / QFN / SOP-16 | `FT232RNL` is 100% P2P; `CP2102N` requires mandatory `22.1k/47.5k` VBUS divider! |
| **48V–800V BMS AFE** | `BQ7694003DBTR` | `LTC6804HG-1` -> `LTC6811HG-1` (isoSPI) | TSSOP-44 / SSOP-48 | `BQ7694003` = 3.3V LDO + CRC (`0x08`); `00` = 2.5V no-CRC (`0x18`)! |
| **4–20mA Loop DAC** | `AD5420AREZ` | `AD5410AREZ` (12-bit), `AD5422BREZ` (V+I) | TSSOP-24-EP | `AD5420` EPAD ties to `GND`, whereas `AD5422` EPAD ties to `-15V AVSS`! |
| **Industrial Flyback** | `UC2844BD1R2G` | *(Never sub `UC3842` in -40°C!)* | SOIC-8 | `UC384x` is 0~70°C commercial; `x844` enforces <50% duty clamp vs `x842` 96% |
| **TCXO RTC & EEPROM** | `DS3231SN`, `M24C64-WMN6TP` | `AT24C256D-SSHM-T` (3.6V max!) | SOIC-16W / SOIC-8 | Verify internal quartz crystal on 2D X-Ray (`DS3231SN` vs MEMS `DS3231M`) |

---

## 2. Indexed Engineering Application Notes (24 Trilingual Guides — EN / RU / ZH)

### Pin-to-Pin Cross-Reference & Drop-In Migration Notes

- **Industrial AC-DC Auxiliary Flyback, TM-PFC & LLC Resonant Design Note: UC2844B vs. UC3842, L6562A+L6599A & VIPer26H**
  - Covered MPNs: `UC2844BD1R2G`, `UC3842BD1R2G`, `L6562ADTR`, `L6599ADTR`, `VIPER22AS-E`, `VIPER26HDTR`
  - [English Note](https://keylinks-tech.com/news/industrial-ac-dc-pfc-llc-flyback-controller-uc2844-l6562a-l6599a-viper22a-design.html) · [На русском](https://keylinks-tech.com/ru/news/industrial-ac-dc-pfc-llc-flyback-controller-uc2844-l6562a-l6599a-viper22a-design.html) · [中文全文](https://keylinks-tech.com/zh/news/industrial-ac-dc-pfc-llc-flyback-controller-uc2844-l6562a-l6599a-viper22a-design.html)
- **Industrial USB-to-UART & Multi-Protocol Bridge Migration Note: FT232RL/RNL, FT2232HL, CP2102N & WCH CH343G**
  - Covered MPNs: `FT232RL-REEL`, `FT232RNL-REEL`, `FT2232HL-REEL`, `CP2102N-A02-GQFN28R`, `CH340CTR`, `CH343GTR`
  - [English Note](https://keylinks-tech.com/news/usb-to-uart-jtag-bridge-cross-reference-ft232rl-ft2232hl-cp2102n-ch343g-esd.html) · [На русском](https://keylinks-tech.com/ru/news/usb-to-uart-jtag-bridge-cross-reference-ft232rl-ft2232hl-cp2102n-ch343g-esd.html) · [中文全文](https://keylinks-tech.com/zh/news/usb-to-uart-jtag-bridge-cross-reference-ft232rl-ft2232hl-cp2102n-ch343g-esd.html)
- **Industrial 10/100M & Gigabit Ethernet PHY Migration Note: DP83848, LAN8720A, RTL8211FI & Motorcomm YT85xx**
  - Covered MPNs: `DP83848IVVX/NOPB`, `LAN8720A-CP-TR`, `RTL8211FI-CG`, `DP83867IRRGZR`, `YT8512C`, `YT8521SH-CA`
  - [English Note](https://keylinks-tech.com/news/industrial-ethernet-phy-cross-reference-dp83848-lan8720a-rtl8211fi-yt8521.html) · [На русском](https://keylinks-tech.com/ru/news/industrial-ethernet-phy-cross-reference-dp83848-lan8720a-rtl8211fi-yt8521.html) · [中文全文](https://keylinks-tech.com/zh/news/industrial-ethernet-phy-cross-reference-dp83848-lan8720a-rtl8211fi-yt8521.html)
- **Zero-Drift & Precision Rail-to-Rail Op-Amp Migration Note: TI OPA2333, OPA2188, ADI AD8606 & 3PEAK / SGMICRO Drop-Ins**
  - Covered MPNs: `OPA2333AIDR`, `OPA2188AIDR`, `OPA2192IDR`, `AD8605ARTZ`, `AD8606ARZ`, `TP5552-SR`
  - [English Note](https://keylinks-tech.com/news/zero-drift-precision-op-amp-cross-reference-opa2333-opa2188-tp5552-sgm8552.html) · [На русском](https://keylinks-tech.com/ru/news/zero-drift-precision-op-amp-cross-reference-opa2333-opa2188-tp5552-sgm8552.html) · [中文全文](https://keylinks-tech.com/zh/news/zero-drift-precision-op-amp-cross-reference-opa2333-opa2188-tp5552-sgm8552.html)
- **STM32F103 & STM32F407 Second-Source Engineering Manual: Migrating to GD32 & WCH CH32V**
  - Covered MPNs: `STM32F103C8T6`, `GD32F103C8T6`, `GD32F303CCT6`, `STM32F407VET6`, `GD32F407VET6`, `CH32V307VCT6`
  - [English Note](https://keylinks-tech.com/news/stm32-to-gd32-ch32v-pin-to-pin-migration-guide.html) · [На русском](https://keylinks-tech.com/ru/news/stm32-to-gd32-ch32v-pin-to-pin-migration-guide.html) · [中文全文](https://keylinks-tech.com/zh/news/stm32-to-gd32-ch32v-pin-to-pin-migration-guide.html)
- **Digital Isolator Substitution Note: ADI ADuM1201/1401, TI ISO77xx & NOVOSENSE NSI82xx**
  - Covered MPNs: `ADUM1201ARZ`, `ADUM1401BRWZ`, `ISO7721FDR`, `ISO7741FDWR`, `NSI8221N0-DSPR`, `NSI8241W0-DSWR`
  - [English Note](https://keylinks-tech.com/news/digital-isolator-cross-reference-adum1401-iso7741-nsi8241.html) · [На русском](https://keylinks-tech.com/ru/news/digital-isolator-cross-reference-adum1401-iso7741-nsi8241.html) · [中文全文](https://keylinks-tech.com/zh/news/digital-isolator-cross-reference-adum1401-iso7741-nsi8241.html)

### Industrial, BMS, Metering & Power Architecture BOM Guides

- **48V–800V LiFePO4 & ESS Battery Management (BMS) Hardware Note: TI BQ769x0 OTP Suffixes vs. ADI LTC6811 isoSPI**
  - Covered MPNs: `BQ7692003PWR`, `BQ7693003DBTR`, `BQ7694003DBTR`, `LTC6804HG-1`, `LTC6811HG-1`, `TCAN1042HGVDRQ1`
  - [English Note](https://keylinks-tech.com/news/multi-cell-bms-afe-bq76940-ltc6811-isospi-cell-balancing-bom-guide.html) · [На русском](https://keylinks-tech.com/ru/news/multi-cell-bms-afe-bq76940-ltc6811-isospi-cell-balancing-bom-guide.html) · [中文全文](https://keylinks-tech.com/zh/news/multi-cell-bms-afe-bq76940-ltc6811-isospi-cell-balancing-bom-guide.html)
- **Industrial PLC Analog Output (AO) & 4–20 mA Transmitter Design Note: ADI AD5410, AD5420, AD5422 & HART Coupling**
  - Covered MPNs: `AD5410AREZ`, `AD5420AREZ`, `AD5422BREZ`, `AD5689RBRUZ`, `AD5662BRJZ`, `MCP4725A0T-E/CH`
  - [English Note](https://keylinks-tech.com/news/industrial-4-20ma-current-loop-dac-ad5410-ad5420-ad5422-plc-output-design.html) · [На русском](https://keylinks-tech.com/ru/news/industrial-4-20ma-current-loop-dac-ad5410-ad5420-ad5422-plc-output-design.html) · [中文全文](https://keylinks-tech.com/zh/news/industrial-4-20ma-current-loop-dac-ad5410-ad5420-ad5422-plc-output-design.html)
- **High-Side DC Rail & PWM Phase Current-Sense Design Note: TI INA219, INA226, INA228 & Enhanced PWM-Rejection INA240**
  - Covered MPNs: `INA219AIDCNR`, `INA226AIDGSR`, `INA228AIDGSR`, `INA233AIDGSR`, `INA240A1PWR`, `INA240A2PWR`
  - [English Note](https://keylinks-tech.com/news/high-side-current-sense-ina226-ina240-bms-motor-pwm-design.html) · [На русском](https://keylinks-tech.com/ru/news/high-side-current-sense-ina226-ina240-bms-motor-pwm-design.html) · [中文全文](https://keylinks-tech.com/zh/news/high-side-current-sense-ina226-ina240-bms-motor-pwm-design.html)
- **24V–60V 3-Phase BLDC & Servo FOC Gate-Driver Manual: TI DRV8301, DRV8302 & Smart-Drive DRV8323**
  - Covered MPNs: `DRV8301DCAR`, `DRV8302DCAR`, `DRV8323RSRGZR`, `DRV8313PWPR`, `DRV8873HPWPR`, `DRV8434PWPR`
  - [English Note](https://keylinks-tech.com/news/bldc-foc-three-phase-gate-driver-drv8301-drv8323-layout-protection.html) · [На русском](https://keylinks-tech.com/ru/news/bldc-foc-three-phase-gate-driver-drv8301-drv8323-layout-protection.html) · [中文全文](https://keylinks-tech.com/zh/news/bldc-foc-three-phase-gate-driver-drv8301-drv8323-layout-protection.html)
- **Sub-GHz LoRa & BLE 5 Industrial Metering BOM Note: Semtech SX1262/1268 vs. SX1276/1278, LLCC68 Limits & nRF52840 RF Design**
  - Covered MPNs: `SX1262IMLTRT`, `SX1268IMLTRT`, `SX1276IMLTRT`, `SX1278IMLTRT`, `LLCC68IMLTRT`, `NRF52840-QIAA-R`
  - [English Note](https://keylinks-tech.com/news/sub-ghz-lora-sx1262-sx1278-ble5-nrf52840-433-868mhz-metering-design.html) · [На русском](https://keylinks-tech.com/ru/news/sub-ghz-lora-sx1262-sx1278-ble5-nrf52840-433-868mhz-metering-design.html) · [中文全文](https://keylinks-tech.com/zh/news/sub-ghz-lora-sx1262-sx1278-ble5-nrf52840-433-868mhz-metering-design.html)
- **Industrial PLC Analog Input & Power Metering ADC Design: AD7606, AD7124-4 & TI ADS124S08**
  - Covered MPNs: `AD7606BSTZ`, `AD7124-4BRUZ`, `AD7793BRUZ`, `ADS124S08IPBSR`, `ADS131M04IPWR`, `REF5025AIDR`
  - [English Note](https://keylinks-tech.com/news/precision-16bit-24bit-industrial-plc-rtd-adc-selection.html) · [На русском](https://keylinks-tech.com/ru/news/precision-16bit-24bit-industrial-plc-rtd-adc-selection.html) · [中文全文](https://keylinks-tech.com/zh/news/precision-16bit-24bit-industrial-plc-rtd-adc-selection.html)
- **EMEA & CIS Cellular IoT Hardware Guide: Migrating 2G SIM800C/M95 to LTE Cat.1 & Cat.4**
  - Covered MPNs: `EC200U-EU`, `EC25-EUX`, `EG800K-EU`, `A7670E`, `A7682E`, `SIM7600E-H`
  - [English Note](https://keylinks-tech.com/news/2g-to-4g-lte-cat1-emea-cis-quectel-simcom-guide.html) · [На русском](https://keylinks-tech.com/ru/news/2g-to-4g-lte-cat1-emea-cis-quectel-simcom-guide.html) · [中文全文](https://keylinks-tech.com/zh/news/2g-to-4g-lte-cat1-emea-cis-quectel-simcom-guide.html)
- **Rugged Industrial RS-485 & CAN-FD Port Design: Galvanic Isolation, Bus Biasing & Surge Protection**
  - Covered MPNs: `ADM2483BRWZ`, `ADM2587EBRWZ`, `THVD1450DR`, `ISO1042QDWRQ1`, `TJA1042T/3`, `SMBJ24CA`
  - [English Note](https://keylinks-tech.com/news/industrial-rs485-modbus-can-fd-isolated-bus-bom-guide.html) · [На русском](https://keylinks-tech.com/ru/news/industrial-rs485-modbus-can-fd-isolated-bus-bom-guide.html) · [中文全文](https://keylinks-tech.com/zh/news/industrial-rs485-modbus-can-fd-isolated-bus-bom-guide.html)
- **12V/24V Commercial Vehicle GLONASS/GPS Telematics Terminal Reference Design & Core BOM**
  - Covered MPNs: `LC76G`, `NEO-M9N-00B`, `EC200U-EU`, `TPS54360BDDAR`, `TJA1051T/3`, `LSM6DS3TR-C`
  - [English Note](https://keylinks-tech.com/news/glonass-gps-vehicle-telematics-tracker-core-bom-guide.html) · [На русском](https://keylinks-tech.com/ru/news/glonass-gps-vehicle-telematics-tracker-core-bom-guide.html) · [中文全文](https://keylinks-tech.com/zh/news/glonass-gps-vehicle-telematics-tracker-core-bom-guide.html)
- **24V & 48V Industrial Rail Power Design: Hot-Plug Voltage Doubling, Thermal Layout & 60V/100V Buck Selection**
  - Covered MPNs: `TPS54360BDDAR`, `TPS54560BDDAR`, `LMR16020PDDAR`, `LM5164DDAR`, `MP4560DN-LF-Z`, `URB2405YMD-6WR3`
  - [English Note](https://keylinks-tech.com/news/24v-48v-wide-vin-industrial-buck-dc-dc-selection-guide.html) · [На русском](https://keylinks-tech.com/ru/news/24v-48v-wide-vin-industrial-buck-dc-dc-selection-guide.html) · [中文全文](https://keylinks-tech.com/zh/news/24v-48v-wide-vin-industrial-buck-dc-dc-selection-guide.html)
- **650V/1200V IGBT & SiC MOSFET Gate-Drive Design: UVLO Thresholds, Miller Turn-On & Isolated Drivers**
  - Covered MPNs: `IKW40N120H3`, `IKW50N65H5`, `IMW120R045M1H`, `FGH60N60SMD`, `UCC21520ADWR`, `NSI6602V-DSWR`
  - [English Note](https://keylinks-tech.com/news/650v-1200v-igbt-sic-mosfet-isolated-gate-driver-pairing.html) · [На русском](https://keylinks-tech.com/ru/news/650v-1200v-igbt-sic-mosfet-isolated-gate-driver-pairing.html) · [中文全文](https://keylinks-tech.com/zh/news/650v-1200v-igbt-sic-mosfet-isolated-gate-driver-pairing.html)

### Supply Chain, Ordering Suffixes & Memory/FPGA Selection

- **STM32G4 Mixed-Signal Digital Power & FOC MCU Design Note: G431, G473 vs. G474 HRTIM, Dual-Bank Flash & Suffix Rules**
  - Covered MPNs: `STM32G431CBT6`, `STM32G473RCT6`, `STM32G473VCT7`, `STM32G474CBT6`, `GD32E103CBT6`, `GD32E103VET6`
  - [English Note](https://keylinks-tech.com/news/stm32g4-mixed-signal-hrtim-digital-power-foc-selection-guide.html) · [На русском](https://keylinks-tech.com/ru/news/stm32g4-mixed-signal-hrtim-digital-power-foc-selection-guide.html) · [中文全文](https://keylinks-tech.com/zh/news/stm32g4-mixed-signal-hrtim-digital-power-foc-selection-guide.html)
- **AMD Xilinx Spartan-6, Artix-7 & Zynq-7000 Engineering Guide: Suffix Substitution, Power Rails & BGA QC**
  - Covered MPNs: `XC6SLX9-2TQG144I`, `XC6SLX16-2FTG256I`, `XC7A35T-2FGG484I`, `XC7A100T-2FGG484I`, `XC7Z010-2CLG400I`, `XC7Z020-2CLG484I`
  - [English Note](https://keylinks-tech.com/news/amd-xilinx-spartan6-artix7-zynq7000-ordering-supply-guide.html) · [На русском](https://keylinks-tech.com/ru/news/amd-xilinx-spartan6-artix7-zynq7000-ordering-supply-guide.html) · [中文全文](https://keylinks-tech.com/zh/news/amd-xilinx-spartan6-artix7-zynq7000-ordering-supply-guide.html)
- **Multi-Source SPI NOR Flash & Industrial DDR3L Memory Guide: Footprints, QE Bits & Bootloader IDs**
  - Covered MPNs: `W25Q128JVSIQ`, `GD25Q128ESIGR`, `MT25QL128ABA1ESE-0SIT`, `W632GG6MB-12`, `MT41K256M16TW-107IT:P`, `IS43TR16256BL-125KBLI`
  - [English Note](https://keylinks-tech.com/news/spi-nor-flash-ddr3l-industrial-memory-cross-reference.html) · [На русском](https://keylinks-tech.com/ru/news/spi-nor-flash-ddr3l-industrial-memory-cross-reference.html) · [中文全文](https://keylinks-tech.com/zh/news/spi-nor-flash-ddr3l-industrial-memory-cross-reference.html)
- **Altera Cyclone IV, MAX 10 & Lattice MachXO2 Design Manual: EPCS Flash Replacement & EQFP-144 Layout**
  - Covered MPNs: `EP4CE10E22I7N`, `EP4CE15F23I7N`, `EP4CE22F17I7N`, `10M08SCE144I7G`, `EPM570T100I5N`, `LCMXO2-4000HC-4TG144I`
  - [English Note](https://keylinks-tech.com/news/intel-altera-cyclone-iv-max10-lattice-fpga-sourcing-guide.html) · [На русском](https://keylinks-tech.com/ru/news/intel-altera-cyclone-iv-max10-lattice-fpga-sourcing-guide.html) · [中文全文](https://keylinks-tech.com/zh/news/intel-altera-cyclone-iv-max10-lattice-fpga-sourcing-guide.html)

### IDEA-STD-1010B Microscopy, 2D X-Ray & Decap Anti-Counterfeit Lab Notes

- **Industrial Parameter EEPROM Brownout Integrity & Counterfeit DS3231SN TCXO RTC Lab Detection Guide**
  - Covered MPNs: `AT24C256D-SSHM-T`, `M24C64-WMN6TP`, `24LC256`, `DS3231SN`, `TPS3820-33DBVR`, `ICE40UP5K-SG48ITR`
  - [English Note](https://keylinks-tech.com/news/industrial-eeprom-rtc-watchdog-at24c256-m24c64-ds3231sn-tps3820-data-corruption-iqc.html) · [На русском](https://keylinks-tech.com/ru/news/industrial-eeprom-rtc-watchdog-at24c256-m24c64-ds3231sn-tps3820-data-corruption-iqc.html) · [中文全文](https://keylinks-tech.com/zh/news/industrial-eeprom-rtc-watchdog-at24c256-m24c64-ds3231sn-tps3820-data-corruption-iqc.html)
- **STM32H7 Series Engineering & Anti-Counterfeit IQC Note: Rev.V vs. Rev.Y Silicon, PWR_CR3 Lock-Out & Spotting Remarked STM32H750 Dies**
  - Covered MPNs: `STM32H743VIT6`, `STM32H743VIT7`, `STM32H743ZIT6`, `STM32H723ZGT6`, `STM32H750VBT6`, `XC7Z020-2CLG484I`
  - [English Note](https://keylinks-tech.com/news/stm32h7-high-performance-mcu-power-domains-suffix-t6-t7-bga-iqc.html) · [На русском](https://keylinks-tech.com/ru/news/stm32h7-high-performance-mcu-power-domains-suffix-t6-t7-bga-iqc.html) · [中文全文](https://keylinks-tech.com/zh/news/stm32h7-high-performance-mcu-power-domains-suffix-t6-t7-bga-iqc.html)
- **Counterfeit & Remarked IC Detection SOP: IDEA-STD-1010B Microscopy, X-Ray & Decapsulation**
  - Covered MPNs: `STM32H743VIT6`, `AD7606BSTZ`, `XC7A35T-2FGG484I`, `IKW40N120H3`, `TPS54560BDDAR`, `MT41K256M16TW-107IT:P`
  - [English Note](https://keylinks-tech.com/news/how-to-detect-counterfeit-remarked-ics-xray-decap-lab.html) · [На русском](https://keylinks-tech.com/ru/news/how-to-detect-counterfeit-remarked-ics-xray-decap-lab.html) · [中文全文](https://keylinks-tech.com/zh/news/how-to-detect-counterfeit-remarked-ics-xray-decap-lab.html)

---

## 3. Spot-Sourcing Anti-Counterfeit IQC Protocol (Shenzhen & Hong Kong Hubs)

1. **Packaging & MSL Verification**: Barcode lot/date-code check, vacuum MBB + desiccant + HIC (< 10% RH for MSL-3) per IPC/JEDEC J-STD-033.
2. **40x–200x Optical Microscopy (IDEA-STD-1010B)**: Acetone blacktop wipe test, mold-cavity ejector depth inspection, and gull-wing lead coplanarity/tin-whisker check.
3. **2D Microfocus X-Ray & Acid Decapsulation**: Die-size/bond-wire topology verification across reel segments and internal crystal verification.

---

## Contact & BOM Quotation

- **Official Website**: https://keylinks-tech.com/ ([BOM & Shortage Sourcing](https://keylinks-tech.com/services.html))
- **Russian / CIS Desk**: https://keylinks-tech.com/ru/ ([Отправить запрос RFQ](https://keylinks-tech.com/ru/contact.html))
- **LinkedIn Company Page**: https://www.linkedin.com/company/keylinks-tech
- **Email**: `enlin@keylinks-tech.com` · **Telegram**: `@keylinks_sales`
