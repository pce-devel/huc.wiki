# Super CD·ROM²

![Super CD·ROM²](https://raw.githubusercontent.com/pce-devel/huc/master/wiki/images/PCEngine_SuperCDRom2.jpg)  
**Super CD·ROM²**

![Super CD·ROM² with interface unit](https://raw.githubusercontent.com/pce-devel/huc/master/wiki/images/PC_Engine_CD-ROM2_Interface_Unit.jpg)  
**Super CD·ROM² with interface unit**

---

## Overview

The Super CD·ROM² is an attachment that fits onto the EXT-BUS connector of all PCE-compatible systems except the PC-Engine Shuttle. It features the following components:

- Single-speed CD-ROM drive.
- 2K of BRAM.
- 512Kx8 ROM containing the [Super System Card](System_Card "Super System Card") (v3.0) program.
- 256Kx8 SRAM accounting for the combined 64K found in the Interface Unit and 192K from the [Super System Card](System_Card "Super System Card").
- Standard 8-pin DIN A/V jack with composite video and stereo audio outputs.
- 40-pin EXT-I/O connector (trapdoor).

---

## Specifications

- **NEC Part No.**: PI-CD1  
- **AC Adapter**: PAD-125  
- **Power Supply**: 12V DC, positive tip, 12W  

---

## Integrated Circuits

The Super CD·ROM² consists of a single PCB that includes the equivalent of the Interface Unit chipset, [Super System Card](System_Card "Super System Card") RAM and ROM, and CD-ROM Player with some minor changes. The following ICs are used:

- **Sony [CXA1081M](https://www.datasheets360.com/part/detail/cxa1081m/4022938022927998157/)**: RF signal processor.  
- **Sony [CXA1082BQ](https://www.alldatasheet.com/datasheet-pdf/pdf/241267/SONY/CXA1082BQ.html)**: Servo signal processor.  
- **Sony [CXD1167Q](https://www.alldatasheet.com/datasheet-pdf/pdf/50604/SONY/CXD1167Q.html)**: PCM decoder and CD control.  
- **NEC [uPD78C14GF](https://pdf1.alldatasheet.com/datasheet-pdf/view/11426/NEC/UPD78C14GF.html)**: Microcontroller.  
- **NEC [uPD6378GF](https://www.alldatasheet.com/datasheet-pdf/pdf/355330/NEC/UPD6378GF.html)**: Microcontroller glue logic.  
- **NEC [uPD4364G](https://www.datasheets360.com/part/detail/upd4364g/5179306570037522277/)**: 8Kx8 SRAM for the microcontroller, presumably to buffer sectors.  
- **Sanyo [LC7881](https://www.datasheets360.com/part/detail/lc7881/2721585500916185436/)**: DAC.  
- **NEC [uPD91317GD](https://www.datasheets.com/en/part-details/upd91317gd-nec-67618443)**: HuC6280 glue logic, ADPCM controller.  
- **Oki [M5205](https://www.alldatasheet.com/datasheet-pdf/pdf/58816/OKI/M5205.html)**: Single channel ADPCM decoder.  
- **[BU4053BF](https://www.datasheetarchive.com/pdf/download.php?id=ca20e02cfa4eb5da051afc2c885cdb86411c9a&type=O&term=BU4053BF)**: 2-channel analog multiplexer for routing CD-DA and ADPCM output through the volume attenuator.  
- **Mitsubishi [MB5113L](https://www.datasheets360.com/part/detail/mb5113l/5363017301872928088/)**: Voltage controlled volume attenuator.  
- **Oki [M41464](https://www.alldatasheet.com/datasheet-pdf/pdf/109345/OKI/M41464.html) (x2)**: 64Kx4 DRAM for ADPCM sample storage.  
- **Sanyo [LC3517BML](https://pdf1.alldatasheet.com/datasheet-pdf/view/10238/SANYO/LC3517BML.html)**: 2Kx8 SRAM, used as BRAM for data backup.  
- **Sony [CXK581001M](https://datasheetspdf.com/pdf/669135/Sony/CXK581001M/1) (x2)**: 128Kx8 SRAM, used as CD-RAM/[Super System Card](System_Card "Super System Card") RAM.  
- **NEC [uPD23HC4001EGW](https://datasheet.octopart.com/uPD23HC4001EGW-NEC-datasheet-126089.pdf)**: 512Kx8 mask ROM, stores the [Super System Card](System_Card "Super System Card") program.

---

## Power Supply

The Super CD·ROM² will run fine using Radio Shack AC adapter #273-1667, which can supply 12V at 800mA. The officially recommended amperage is unknown.
