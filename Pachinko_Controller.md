# Pachinko Controller

---

## Description

- **Model**: CJPC-101  
- **Manufacturer**: Coconuts  
- **Designer**: *Possibly Hori*  

The Pachinko controller is identical to the Famicom one except that the buttons and dial are yellow instead of red.  
On the technical side, it functions as a standard joypad with an analog trigger (or dial).

---

## Supporting Games

- **Pachio-Kun Jūban Shōbu** - パチ夫くん十番勝負  
- **Pachio-Kun Maboroshi No Densetsu** - パチ夫くん幻の伝説  
- **Pachio-Kun Warau Uchū** - パチ夫くん笑う宇宙  
- **Pachio-Kun 3 Pachisuro & Pachinko** - パチ夫くん3パチスロ＆パチ  

---

## Interface

| **Poll #** | **Up** | **Down** | **Left** | **Right** | **Run** | **Select** | **I** | **II** | **B0** | **B1** | **B2** | **B3** | **B4** | **B5** | **B6** | **B7** |
|------------|--------|----------|----------|-----------|---------|------------|-------|--------|--------|--------|--------|--------|--------|--------|--------|--------|
| **1**      | x      | x        | x        | x         | colspan="12" |       |        |        |        |        |        |        |        |        |        |
| **2**      | colspan="4" |      | x       | x          | x       | x          | colspan="8" |         |        |        |        |        |        |        |
| **3**      | colspan="8" |      | x       | x          | x       | x          | colspan="4" |         |        |        |        |        |        |        |
| **4**      | colspan="12" |      | x       | x          | x       | x          |        |        |        |        |        |        |        |        |

The dial value is read on the 2nd and 3rd polls. Its value ranges from **`$84`** to **`$fb`**.  
In **Pachio-Kun Jūban Shōbu (パチ夫くん十番勝負)**, it is clamped between **`$9c`** and **`$ef`**.

Note: It will act as a standard joypad when plugged into a multi-tap.

---

## Images

*(No images were provided. Placeholder section for future content.)*
