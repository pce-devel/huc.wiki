# The PC Engine Expansion Port

The PC Engine expansion includes pins for just about everything, including the entire cartridge port, RGB, audio, video, and a few other things. It also has access to the communications between the video chip and the CPU.

---

## Expansion Port Pinout
![Expansion Port Pinout](https://raw.githubusercontent.com/pce-devel/huc/master/wiki/images/PCEngineExpansionPort.png
) 
<table class="connector"><tr valign="top"><th bgcolor="#bbbbbb"><br></th><th bgcolor="#bbbbbb">1</th><th bgcolor="#bbbbbb">2</th><th bgcolor="#bbbbbb">3</th><th bgcolor="#bbbbbb">4</th><th bgcolor="#bbbbbb">5</th><th bgcolor="#bbbbbb">6</th><th bgcolor="#bbbbbb">7</th><th bgcolor="#bbbbbb">8</th><th bgcolor="#bbbbbb">9</th><th bgcolor="#bbbbbb">10</th><th bgcolor="#bbbbbb">11</th><th bgcolor="#bbbbbb">12</th><th bgcolor="#bbbbbb">13</th><th bgcolor="#bbbbbb">14</th><th bgcolor="#bbbbbb">15</th><th bgcolor="#bbbbbb">16</th><th bgcolor="#bbbbbb">17</th><th bgcolor="#bbbbbb">18</th><th bgcolor="#bbbbbb">19</th><th bgcolor="#bbbbbb">20</th><th bgcolor="#bbbbbb">21</th><th bgcolor="#bbbbbb">22</th><th bgcolor="#bbbbbb">23</th></tr><tr valign="top"><th bgcolor="#bbbbbb">C</th><td bgcolor="#ff9966">SNDR</td><td bgcolor="#444444"><font color="white">GND</font></td><td bgcolor="#ccccff">HuD</td><td bgcolor="#00dcff">CEK</td><td bgcolor="#e6ff00">A17</td><td bgcolor="#e6ff00">A13</td><td bgcolor="#e6ff00">A11</td><td bgcolor="#444444"><font color="white">GND</font></td><td bgcolor="#3deb3d">D2</td><td bgcolor="#3deb3d">D4</td><td bgcolor="#3deb3d">D6</td><td bgcolor="#3deb3d">D7</td><td bgcolor="#e6ff00">A1</td><td bgcolor="#e6ff00">A3</td><td bgcolor="#e6ff00">A4</td><td bgcolor="#e6ff00">A6</td><td bgcolor="#444444"><font color="white">GND</font></td><td bgcolor="#e6ff00">A15</td><td bgcolor="#e6ff00">A19</td><td bgcolor="#444444"><font color="white">GND</font></td><td bgcolor="#444444"><font color="white">Vout</font></td><td bgcolor="#ff9966">Sync</td><td bgcolor="#ff9966">Blu</td></tr><tr valign="top"><th bgcolor="#bbbbbb">B</th><td bgcolor="#ff9966">SNDin</td><td bgcolor="#ccccff">CDD</td><td bgcolor="#ccccff">HSM</td><td bgcolor="#ccccff">/WR</td><td bgcolor="#00dcff">VU</td><td bgcolor="#e6ff00">A8</td><td bgcolor="#ccccff">/OE</td><td bgcolor="#3deb3d">D0</td><td bgcolor="#3deb3d">D3</td><td bgcolor="#3deb3d">D5</td><td bgcolor="#00dcff">HSn</td><td bgcolor="#e6ff00">A0</td><td bgcolor="#e6ff00">A2</td><td
bgcolor="#00dcff">VD6</td><td bgcolor="#e6ff00">A5</td><td bgcolor="#e6ff00">A7</td><td bgcolor="#e6ff00">A12</td><td bgcolor="#e6ff00">A16</td><td bgcolor="#ccccff">A20</td><td bgcolor="#00dcff">/RDY</td><td bgcolor="#ccccff">IRQ2</td><td bgcolor="#ccccff">/RST</td><td bgcolor="#ff9966">Grn</td></tr><tr valign="top"><th bgcolor="#bbbbbb">A</th><td bgcolor="#ff9966">SNDL</td><td bgcolor="#444444"><font color="white">Vout</font></td><td bgcolor="#00dcff">VS</td><td bgcolor="#e6ff00">A18</td><td bgcolor="#e6ff00">A14</td><td bgcolor="#e6ff00">A9</td><td bgcolor="#e6ff00">A10</td><td bgcolor="#3deb3d">D1</td><td bgcolor="#00dcff">PCC</td><td bgcolor="#00dcff">VSn</td><td bgcolor="#444444"><font color="white">Vin</font></td><td bgcolor="#00dcff">VD8</td><td bgcolor="#00dcff">VD7</td><td bgcolor="#444444"><font color="white">Vin</font></td><td bgcolor="#00dcff">VD5</td><td bgcolor="#00dcff">VD4</td><td bgcolor="#00dcff">VD3</td><td bgcolor="#00dcff">VD2</td><td bgcolor="#00dcff">VD1</td><td bgcolor="#00dcff">VD0</td><td bgcolor="#444444"><font color="white">GND</font></td><td bgcolor="#ff9966">Vid</td><td bgcolor="#ff9966">Red</td></tr><tr><td colspan="24" bgcolor="white"><center><table border="0"><tr><td bgcolor="#444444">&nbsp;&nbsp;&nbsp;&nbsp;</td><td bgcolor="white">Power</td><td bgcolor="#ff9966">&nbsp;&nbsp;&nbsp;&nbsp;</td><td bgcolor="white">Audio/Video</td><td bgcolor="#3deb3d">&nbsp;&nbsp;&nbsp;&nbsp;</td><td bgcolor="white">Data Bus</td><td bgcolor="#e6ff00">&nbsp;&nbsp;&nbsp;&nbsp;</td><td bgcolor="white">Address Bus</td><td bgcolor="#ccccff">&nbsp;&nbsp;&nbsp;&nbsp;</td><td bgcolor="white">System Functions</td><td bgcolor="#00dcff">&nbsp;&nbsp;&nbsp;&nbsp;</td><td bgcolor="white">Video Bus (?)</td></tr></table></center></td></tr></table>

---

## The PC Shuttle Expansion Port
![PCShuttle Expansion Port](https://raw.githubusercontent.com/pce-devel/huc/master/wiki/images/PCShuttleExpansionPort.png
) 
The PC Engine Shuttle has a cut-down expansion connector. The primary change is the removal of the video bus pins and the IRQ2 pin, preventing the Shuttle from using a CD-ROM peripheral.

### Shuttle Port Pinout

<table class="connector"><tr valign="top"><th bgcolor="#bbbbbb"></th><th bgcolor="#bbbbbb">1</th><th bgcolor="#bbbbbb">2</th><th bgcolor="#bbbbbb">3</th><th bgcolor="#bbbbbb">4</th><th bgcolor="#bbbbbb">5</th><th bgcolor="#bbbbbb">6</th><th bgcolor="#bbbbbb">7</th><th bgcolor="#bbbbbb">8</th><th bgcolor="#bbbbbb">9</th><th bgcolor="#bbbbbb">10</th><th bgcolor="#bbbbbb">11</th><th bgcolor="#bbbbbb">12</th><th bgcolor="#bbbbbb">13</th><th bgcolor="#bbbbbb">14</th><th bgcolor="#bbbbbb">15</th><th bgcolor="#bbbbbb">16</th></tr><tr valign="top"><th bgcolor="#bbbbbb">C</th><td bgcolor="#444444"><font color="white">GND</font></td><td bgcolor="#444444"><font color="white">Vout</font></td><td bgcolor="#e6ff00">A07</td><td bgcolor="#e6ff00">A04</td><td bgcolor="#e6ff00">A01</td><td bgcolor="#444444"><font color="white">GND</font></td><td bgcolor="#3deb3d">D2</td><td bgcolor="#3deb3d">D5</td><td bgcolor="#444444"><font color="white">GND</font></td><td bgcolor="#e6ff00">A10</td><td bgcolor="#e6ff00">A08</td><td bgcolor="#e6ff00">A17</td><td bgcolor="#444444"><font color="white">GND</font></td><td bgcolor="#ccccff">/OE</td><td bgcolor="#ccccff">CDD</td><td bgcolor="#444444"><font color="white">GND</font></td></tr><tr valign="top"><th bgcolor="#bbbbbb">B</th><td bgcolor="#444444"><font color="white">GND</font></td><td bgcolor="#444444"><font color="white">Vout</font></td><td bgcolor="#e6ff00">A12</td><td bgcolor="#e6ff00">A05</td><td bgcolor="#e6ff00">A02</td><td bgcolor="#444444"><font color="white">GND</font></td><td bgcolor="#3deb3d">D1</td><td bgcolor="#3deb3d">D4</td><td bgcolor="#3deb3d">D7</td><td bgcolor="#e6ff00">A20</td><td bgcolor="#e6ff00">A09</td><td bgcolor="#e6ff00">A14</td><td bgcolor="#444444"><font color="white">GND</font></td><td bgcolor="#ccccff">HSM</td><td bgcolor="#444444"><font color="white">Vout</font></td><td bgcolor="#444444"><font color="white">GND</font></td></tr><tr valign="top"><th bgcolor="#bbbbbb">A</th><td bgcolor="#e6ff00">A19</td><td bgcolor="#e6ff00">A16</td><td
bgcolor="#e6ff00">A15</td><td bgcolor="#e6ff00">A06</td><td bgcolor="#e6ff00">A03</td><td bgcolor="#e6ff00">A00</td><td bgcolor="#3deb3d">D0</td><td bgcolor="#3deb3d">D3</td><td bgcolor="#3deb3d">D6</td><td bgcolor="#444444"><font color="white">GND</font></td><td bgcolor="#e6ff00">A11</td><td bgcolor="#e6ff00">A13</td><td bgcolor="#e6ff00">A18</td><td bgcolor="#ccccff">/WR</td><td bgcolor="#444444"><font color="white">Vout</font></td><td bgcolor="#ccccff">/RST</td></tr><tr><td colspan="17" bgcolor="white"><center><table border="0"><tr><td bgcolor="#444444">&nbsp;&nbsp;&nbsp;&nbsp;</td><td bgcolor="white">Power</td><td bgcolor="#3deb3d">&nbsp;&nbsp;&nbsp;&nbsp;</td><td bgcolor="white">Data Bus</td><td bgcolor="#e6ff00">&nbsp;&nbsp;&nbsp;&nbsp;</td><td bgcolor="white">Address Bus</td><td bgcolor="#ccccff">&nbsp;&nbsp;&nbsp;&nbsp;</td><td bgcolor="white">System Functions</td></tr></table></center></td></tr></table>

---

## Label Explanations

Most of the functions in the PCE chart are active low.

### System Functions

| **Label** | **Description**                                                                                           |
|-----------|-----------------------------------------------------------------------------------------------------------|
| **OE**    | Output Enable: Activates ROM chips and enables output.                                                    |
| **CDD**   | CD Detect (aka K7 and Input Bit 7): Used for detecting the presence of a CD expansion unit.                |
| **HuD**   | HuCard Detect: Indicates the presence of a HuCard in the slot (cart port pin 1 is low).                   |
| **HSM**   | High Speed Mode: Determines if the system runs at full speed (7.15909 MHz) or low speed (1.7897725 MHz).   |
| **RST**   | Reset: Resets the machine.                                                                                |
| **R/W**   | Read / Write: When set low, the data bus is in WRITE mode.                                                |
| **/RDY**  | Ready: No additional description provided.                                                                |
| **IRQ2**  | Interrupt 2: Used to trigger events in the [HuC6270](HuC6270 "HuC6270").                                 |
| **A20**   | Often used as CE (Chip Enable). Activates ROM chips and enables output.                                   |

---

### Power

| **Label** | **Description**                                                                       |
|-----------|---------------------------------------------------------------------------------------|
| **Vout**  | Voltage Out: +5V power supply for peripherals connected to the expansion port.        |
| **Vin**   | Voltage In: Sends power directly to the PC Engine, bypassing the power switch.        |

---

### Audio

| **Label** | **Description**                                                                       |
|-----------|---------------------------------------------------------------------------------------|
| **SNDR**  | Sound Right: The right audio channel.                                                |
| **SNDL**  | Sound Left: The left audio channel.                                                  |
| **SNDin** | Sound Input: Single-channel audio input.                                             |

---

### Video Bus

| **Label** | **Description**                                                                       |
|-----------|---------------------------------------------------------------------------------------|
| **HSn**   | Horizontal Sync: No additional description provided.                                 |
| **VSn**   | Vertical Sync: No additional description provided.                                   |
| **PCC**   | Pixel Clock: Possible values: 5.3693175 / 7.15909 / 10.738635 MHz.                   |
| **VS**    | Unknown.                                                                             |
| **VU**    | Unknown.                                                                             |
| **VD0 - VD3** | Video Bus Lines 0 - 3: Four-bit pixel value.                                      |
| **VD4 - VD7** | Video Bus Lines 4 - 7: Four-bit palette value.                                   |
| **VD8**   | Video Bus Line 8: High for sprite/border pixels, low for background pixels.          |

**Note:** VD0 - VD8 are directly connected to the [HuC6260](HuC6260 "HuC6260") VCE.

---

[More information gathered from GameSX.com](http://www.gamesx.com/misctech/pcebp.php)
