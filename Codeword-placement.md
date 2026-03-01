# Codeword Placement

Codeword placement is the process of mapping the final bitstream (data codewords + error correction codewords) onto the QR code's grid. This process follows a specific geometric path while respecting "reserved" areas used for structural synchronization.

## 1. The Zigzag Path
The bitstream is placed starting from the **bottom-right corner** of the matrix. The placement moves in columns that are **two modules wide**.

*   **Internal Movement:** Within each 2-module column, the bits are placed in a zigzag fashion between the right and left modules.
*   **Vertical Direction:** The path moves **upward** until it hits the top of the matrix, then shifts left by two modules and moves **downward**.
*   **The "Snake" Pattern:** This continues back and forth (Up-Down-Up) until it reaches the left side of the QR code.

## 2. Skipping Reserved Modules
The placement algorithm must "jump over" any modules that are already occupied by the QR code's functional patterns. If the path encounters any of the following, it skips that module and moves to the next available one in the zigzag sequence:

*   **Finder Patterns:** The large squares in the corners.
*   **Separators:** The white borders around the finders.
*   **Alignment Patterns:** The smaller squares used for perspective correction.
*   **Timing Patterns:** The horizontal and vertical dotted lines.
*   **Version/Format Information:** The areas containing metadata about the QR code.

<p align="center"><img src="./images/Symbol_7_placed.svg" alt="Reserved area"/></p>

> [!IMPORTANT]
> When the path reaches the **Vertical Timing Pattern** (usually at column index 6), the entire column is skipped, and the 2-module wide strip effectively "jumps" one extra module to the left.

## 3. Placement Order
The bitstream is laid out in the following sequence:

1.  **Data Codewords:** The actual message encoded into 8-bit segments.
2.  **Error Correction Codewords:** The Reed-Solomon blocks generated for recovery.
3.  **Remainder Bits:** If the total number of available modules isn't a multiple of 8, "0" bits (white modules) are added to fill the remaining gaps.

## 4. Visualizing the Traversal


| Step | Column | Direction | Action |
| :--- | :--- | :--- | :--- |
| **1** | $N, N-1$ | Upward | Zigzag between right/left modules. |
| **2** | $N-2, N-3$ | Downward | Shift left, move toward bottom. |
| **3** | ... | ... | Repeat until column 7. |
| **4** | $6$ | Skip | Jump over the vertical timing pattern. |
| **5** | $5, 4$ | ... | Continue zigzag until finished. |

---

# QR Code Placement Walkthrough (Version 1-Q)

This walkthrough maps a message of **26 codewords** onto a **21x21** grid.

## 1. Bitstream Data
The message converted to 8-bit codewords:

```
[32, 91, 11, 120, 209, 114, 220, 77, 67, 64, 236, 17, 236, 168, 72, 22, 82, 217, 54, 156, 0, 46, 15, 180, 122, 16]
```

To base 2:

```
['00100000', '01011011', '00001011', '01111000', '11010001', '01110010', '11011100', '01001101', '01000011', '01000000', '11101100', '00010001', '11101100', '10101000', '01001000', '00010110', '01010010', '11011001', '00110110', '10011100', '00000000', '00101110', '00001111', '10110100', '01111010', '00010000']
```


## 2. The Placement Path (Snake Traversal)

<p align="center">
  <img src="./images/Zigzag.svg" alt="Zigzag traverse"/>
</p>


| Strip | Columns | Direction | Vertical Range | Notes |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 20, 19 | **UP** | 20 → 9 | Stops at Top-Right Finder border |
| 2 | 18, 17 | **DOWN** | 9 → 20 | |
| 3 | 16, 15 | **UP** | 20 → 9 | |
| 4 | 14, 13 | **DOWN** | 9 → 20 | |
| 5 | 12, 11 | **UP** | 20 → 0 | **Skip Row 6** (Timing Pattern) |
| 6 | 10, 9 | **DOWN** | 0 → 20 | **Skip Row 6** (Timing Pattern) |
| 7 | 8, 7 | **UP** | 12 → 9 | Starts above Bottom-Left Finder |
| -- | **6** | -- | -- | **SKIP COLUMN 6** (Vertical Timing) |
| 8 | 5, 4 | **DOWN** | 9 → 12 | Path between Finders |
| 9 | 3, 2 | **UP** | 12 → 9 | |
| 10 | 1, 0 | **DOWN** | 9 → 12 | Final strip |

## 3. Initial Codeword Mapping (Example: Codeword 1)
**Value:** `32` | **Binary:** `00100000`


| Bit | Value | Coordinate (r, c) | Side |
| :--- | :--- | :--- | :--- |
| 1 | 0 | (20, 20) | Right |
| 2 | 0 | (20, 19) | Left |
| 3 | 1 | (19, 20) | Right |
| 4 | 0 | (19, 19) | Left |
| 5 | 0 | (18, 20) | Right |
| 6 | 0 | (18, 19) | Left |
| 7 | 0 | (17, 20) | Right |
| 8 | 0 | (17, 19) | Left |

---

## 4. Visual Progression

### Upward Placement

First module:
<p align="center"><img src="./images/Module_1_upword_placement.svg" alt="First module"/></p>

Second module:
<p align="center"><img src="./images/Module_2_upword_placement.svg" alt="Second module"/></p>

Third module:
<p align="center"><img src="./images/Module_3_upword_placement.svg" alt="Third module"/></p>

Codeword 1 (Complete):
<p align="center"><img src="./images/Codeword_1_upword_placement.svg" alt="Codeword 1"/></p>

Codeword 3:
<p align="center"><img src="./images/Codeword_3_placement.svg" alt="Codeword 3"/></p>

### Downward Placement

First module downward:
<p align="center"><img src="./images/Module_1_downword_placement.svg" alt="First module down"/></p>

Second module downward:
<p align="center"><img src="./images/Module_2_downword_placement.svg" alt="Second module down"/></p>

Third module downward:
<p align="center"><img src="./images/Module_3_downword_placement.svg" alt="Third module down"/></p>

Codeword 4:
<p align="center"><img src="./images/Codeword_4_downword_placement.svg" alt="Codeword 4"/></p>

Codeword 6:
<p align="center"><img src="./images/Codeword_6_placement.svg" alt="Codeword 6"/></p>

Codeword 13:
<p align="center"><img src="./images/Codeword_13_upword_placement.svg" alt="Codeword 6"/></p>

### Handling Collisions
At the **13th codeword**, we have placed all data. We then begin placing parity (Error Correction) codewords.

**The Timing Pattern Collision:**
At the **16th codeword**, the path hits the Horizontal Timing Pattern. The algorithm must jump over these reserved modules.

<p align="center"><img src="./images/Timing_pattern_collision.svg" alt="Collision"/></p>

**Final State:**
The **26th codeword** is placed at the end of the bitstream, completing the grid.

<p align="center"><img src="./images/Codeword_26_placement.svg" alt="Final Codeword"/></p>

> [!TIP]
> **Optimization: Background Rendering**
> You do not need to explicitly "draw" white modules. By initializing your grid with a white background, you only need to render the **black modules**. This significantly reduces the number of draw calls and simplifies the logic to a single conditional check.
