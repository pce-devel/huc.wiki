# Avenue Pad 6

![Avenue Pad 6](https://raw.githubusercontent.com/pce-devel/huc/master/wiki/images/Avenue_Pad_6_-_with_box.jpg)  
**Avenue Pad 6**

---

## Description

**Model:** NAPD-1002  

The Avenue Pad 6 had six buttons in place of the regular two on the [Turbo Pad](https://raw.githubusercontent.com/pce-devel/huc/master/wiki/images/Turbo_Pad.png). It featured four switches:  
- SlowMo  
- Turbo for I  
- Turbo for II  
- A switch to enable two-button compatibility mode.

---

## Supporting Games

- Variable Geo  
- Art of Fighting  
- Ryuko No Ken  
- Fatal Fury Special  
- Street Fighter II: Champion Edition  
- Strip Fighter 2  
- World Heroes 2  
- Ys 4 (*unconfirmed*)

---

## Images

![Front of Avenue Pad 6 box](https://raw.githubusercontent.com/pce-devel/huc/master/wiki/images/Avenue_Pad_6_-_box_front.jpg)  
**Front of Avenue Pad 6 box**

![Back of Avenue Pad 6 box](https://raw.githubusercontent.com/pce-devel/huc/master/wiki/images/Avenue_Pad_6_-_box_back.jpg)  
**Back of Avenue Pad 6 box**

![Avenue Pad 6 - Slanted](https://raw.githubusercontent.com/pce-devel/huc/master/wiki/images/Avenue_Pad_6_-_slanted.jpg)  

![Avenue Pad 6 - With Box](https://raw.githubusercontent.com/pce-devel/huc/master/wiki/images/Avenue_Pad_6_-_with_box.jpg)  

---

## Interface

The PC Engine controller uses a **74HC157 IC**, which is a quad 2-line-to-1-line data selector/multiplexer with non-inverting output. The console polls the controller multiple times to retrieve its state. This table shows the order in which the information is polled (left to right) and the poll cycle it is retrieved in (top to bottom).

| **Poll #** | **Up** | **Down** | **Left** | **Right** | **Run** | **Select** | **I** | **II** | **III** | **IV** | **V** | **VI** |
|------------|--------|----------|----------|-----------|---------|------------|-------|--------|---------|-------|-------|-------|
| **1**      | x      | x        | x        | x         | colspan="8" |         |       |        |         |       |       |
| **2**      | colspan="4" |      | x       | x          | x       | x          | colspan="4" |         |       |       |
| **3**      | colspan="8" |      | x       | x          | x       | x          |       |       |         |       |       |

---

## Schematics

![Front of Avenue Pad 6 PCB](https://raw.githubusercontent.com/pce-devel/huc/master/wiki/images/Avenue_Pad_6_-_PCB_front.jpg)  
**Front of Avenue Pad 6 PCB**

![Back of Avenue Pad 6 PCB](https://raw.githubusercontent.com/pce-devel/huc/master/wiki/images/Avenue_Pad_6_-_PCB_back.jpg)  
**Back of Avenue Pad 6 PCB**

![PCE Pad 6](https://raw.githubusercontent.com/pce-devel/huc/master/wiki/images/PCEpad6.png)  

![Avenue Pad 6 Schematic](https://raw.githubusercontent.com/pce-devel/huc/master/wiki/images/Avenue_Pad_6_Schematic.png)
