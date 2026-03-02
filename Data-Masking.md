# QR Code Masking

Masking is the final transformation applied to the QR code grid. Its purpose is
to ensure the QR code is easily readable by scanning software by preventing
large clusters of same-colored modules or patterns that mimic the **Finder
Patterns**.

## 1. Why Masking?

Without masking, certain data patterns could create:

- **Large blocks** of all-black or all-white modules.
- **Patterns** that look like the $7 \times 7$ Finder squares, causing the
  scanner to lose focus.
- **Long lines** that break the synchronization of the Timing Patterns.

## 2. The XOR Masking Process

Masking is applied **only** to the data and error correction codewords.
**Reserved areas** (Finders, Timing, Format info) are never masked.

1. For every module at coordinate $(r, c)$ in the data area:
2. Check if the module satisfies the mathematical condition of the chosen **Mask
   Pattern**.
3. If the condition is **True**, flip the module color (Black $\leftrightarrow$
   White).
4. If the condition is **False**, leave the module as is.

## 3. The 8 Standard Mask Patterns

The encoder tests all 8 patterns and selects the one that results in the most
"balanced" grid.

| Mask ID | Binary | Formula (Condition for Inversion)                                     |
| :------ | :----- | :-------------------------------------------------------------------- |
| **0**   | `000`  | $(row + col) \pmod 2 = 0$                                             |
| **1**   | `001`  | $row \pmod 2 = 0$                                                     |
| **2**   | `010`  | $col \pmod 3 = 0$                                                     |
| **3**   | `011`  | $(row + col) \pmod 3 = 0$                                             |
| **4**   | `100`  | $(\lfloor row / 2 \rfloor + \lfloor col / 3 \rfloor) \pmod 2 = 0$     |
| **5**   | `101`  | $((row \cdot col) \pmod 2) + ((row \cdot col) \pmod 3) = 0$           |
| **6**   | `110`  | $(((row \cdot col) \pmod 2) + ((row \cdot col) \pmod 3)) \pmod 2 = 0$ |
| **7**   | `111`  | $(((row \cdot col) \pmod 3) + ((row + col) \pmod 2)) \pmod 2 = 0$     |

## 4. Penalty Score Calculation

To decide which mask is "best," the encoder calculates a **Penalty Score** for
each masked grid. The mask with the **lowest total score** is used for the final
QR code.

| Rule   | Description                                               | Penalty             |
| :----- | :-------------------------------------------------------- | :------------------ |
| **N1** | 5+ consecutive modules of the same color in a row/column. | $3 + (n - 5)$       |
| **N2** | Every $2 \times 2$ block of the same color.               | $3$ per block       |
| **N3** | Patterns matching the Finder ratio ($1:1:3:1:1$).         | $40$ per pattern    |
| **N4** | Deviation from $50\%$ total black modules.                | $10$ per $5\%$ step |

---

# Masking Walkthrough

After placing codewords, the encoder iterates through the 8 standard masks.
Below is the technical evaluation for **Mask 0**.

<div align="center"> <img src="./images/Codeword_26_placement.svg" alt="26th codeword placement"/></div>

The matrix:

```ts
[
    [1, 1, 1, 1, 1, 1, 1, 0, null, 1, 1, 0, 1, 0, 1, 1, 1, 1, 1, 1, 1],
    [1, 0, 0, 0, 0, 0, 1, 0, null, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 1],
    [1, 0, 1, 1, 1, 0, 1, 0, null, 0, 1, 1, 0, 0, 1, 0, 1, 1, 1, 0, 1],
    [1, 0, 1, 1, 1, 0, 1, 0, null, 1, 0, 1, 0, 0, 1, 0, 1, 1, 1, 0, 1],
    [1, 0, 1, 1, 1, 0, 1, 0, null, 0, 0, 0, 1, 0, 1, 0, 1, 1, 1, 0, 1],
    [1, 0, 0, 0, 0, 0, 1, 0, null, 1, 1, 1, 0, 0, 1, 0, 0, 0, 0, 0, 1],
    [1, 1, 1, 1, 1, 1, 1, 0, 1, 0, 1, 0, 1, 0, 1, 1, 1, 1, 1, 1, 1],
    [0, 0, 0, 0, 0, 0, 0, 0, null, 1, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0],
    [null, null, null, null, null, null, 1, null, null, 0, 1, 0, 0, null, null, null, null, null, null, null, null],
    [0, 0, 0, 1, 0, 1, 0, 1, 1, 0, 1, 0, 0, 1, 0, 1, 1, 1, 0, 1, 1],
    [1, 0, 0, 1, 1, 1, 1, 1, 1, 1, 0, 0, 1, 0, 0, 0, 0, 1, 1, 0, 1],
    [0, 0, 1, 1, 1, 0, 0, 0, 0, 1, 1, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0],
    [0, 0, 1, 0, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0, 0, 0, 0],
    [0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 1, 1, 0, 1, 1, 1, 1],
    [1, 1, 1, 1, 1, 1, 1, 0, null, 0, 0, 0, 1, 0, 1, 1, 1, 1, 0, 0, 1],
    [1, 0, 0, 0, 0, 0, 1, 0, null, 0, 0, 0, 1, 1, 1, 0, 0, 0, 0, 1, 0],
    [1, 0, 1, 1, 1, 0, 1, 0, null, 0, 0, 0, 1, 0, 0, 1, 0, 1, 0, 1, 0],
    [1, 0, 1, 1, 1, 0, 1, 0, null, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0],
    [1, 0, 1, 1, 1, 0, 1, 0, null, 0, 1, 1, 1, 1, 0, 1, 1, 1, 1, 0, 0],
    [1, 0, 0, 0, 0, 0, 1, 0, null, 1, 1, 0, 1, 0, 0, 1, 0, 0, 0, 0, 1],
    [1, 1, 1, 1, 1, 1, 1, 0, null, 0, 1, 1, 1, 1, 0, 1, 1, 0, 1, 0, 0]
]
```

The encoder iterates through Mask 0 to Mask 7.

> [!IMPORTANT]
> Masking applies exclusively to the **Data and Error Correction** region.
> Reserved areas (Finders, Timing, etc.) remain untouched.
>
> <div align="center">
>   <img src="./images/Encoding_region.svg" alt="Encoding region"/>
> </div>

---

## Evaluation: Mask 0

### N1: Consecutive Color Penalty

**Score: 165**

- **Logic:** Penalizes streaks of 5 or more modules of the same color in any row
  or column.
- **Impact:** Long monochromatic streaks make it difficult for optical sensors
  to distinguish individual module boundaries.
- **Formula:** $3 + (n - 5)$ points per streak (where $n$ is streak length).

<div align="center">
  <img src="./images/Penalties_1_applied.svg" alt="Penalty N1 visualization"/>
</div>

### N2: 2x2 Block Penalty

**Score: 90**
 
- **Logic:** Every solid $2 \times 2$ square of a single color (all dark or all
  light).
- **Impact:** Large "clumps" of color create dead zones with no edges, which can
  cause the scanner to lose tracking synchronization.
- **Score Calculation:** 3 points per $2 \times 2$ block.

<div align="center">
  <img src="./images/Penalties_2_applied.svg" alt="Penalty N2 visualization"/>
</div>

### N3: Ratio Pattern Penalty

**Score: 80**

- **Logic:** Detects patterns that mimic the $1:1:3:1:1$ ratio
  (black-white-black[3x]-white-black) if the light area of more than 4 module
  wide exists after or before.
- **Impact:** This is a critical penalty. These patterns look like Finder
  Patterns, potentially causing the scanner to misalign or fail to locate the
  actual corners of the QR code.
- **Score Calculation:** 40 points per occurrence.

<div align="center">
  <img src="./images/Penalties_3_applied.svg" alt="Penalty N3 visualization"/>
</div>

### N4: Global Balance Penalty

**Score: 10**

- **Logic:** Evaluates the deviation of the total dark module count from the
  ideal $50\%$ ratio.
- **Impact:** If the overall code is significantly too dark or too light, global
  thresholding fails, making it impossible for the scanner to distinguish data
  from the background.
- **Result:** The current ratio is **44.90%**. This **5.10%** deviation from the
  center triggers the first penalty bracket.

<div align="center">
  <img src="./images/Penalty_distribution.svg" alt="N4 Distribution Chart"/>
</div>

---

<table>
<thead>
  <tr>
    <th align="center">Mask ID</th>
    <th style="text-align: center;">Binary</th>
    <th style="text-align: center;">Penalties</th>
    <th style="text-align: center;">Points</th>
    <th style="text-align: center;">Score</th>
    <th style="text-align: center;">Image</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="4" align="center"><b>0</b></td>
    <td rowspan="4" align="center"><b>000</b></td>
    <td align="center">Penalty 1</td>
    <td align="center">165</td>
    <td rowspan="4" align="center">345</td>
    <td rowspan="4" align="center"><img src="./images/Mask_0_applied.svg" alt="Image"/></td>
  </tr>
  <tr>
    <td align="center">Penalty 2</td>
    <td align="center">90</td>
  </tr>
  <tr>
    <td align="center">Penalty 3</td>
    <td align="center">80</td>
  </tr>
  <tr>
    <td align="center">Penalty 4</td>
    <td align="center">10</td>
  </tr>
  <tr>
    <td rowspan="4" align="center"><b>1</b></td>
    <td rowspan="4" align="center"><b>001</b></td>
    <td align="center">Penalty 1</td>
    <td align="center">162</td>
    <td rowspan="4" align="center">270</td>
    <td rowspan="4" align="center"><img src="./images/Mask_1_applied.svg" alt="Image"/></td>
  </tr>
  <tr>
    <td align="center">Penalty 2</td>
    <td align="center">108</td>
  </tr>
  <tr>
    <td align="center">Penalty 3</td>
    <td align="center">0</td>
  </tr>
  <tr>
    <td align="center">Penalty 4</td>
    <td align="center">0</td>
  </tr>
  <tr>
    <td rowspan="4" align="center"><b>2</b></td>
    <td rowspan="4" align="center"><b>010</b></td>
    <td align="center">Penalty 1</td>
    <td align="center">184</td>
    <td rowspan="4" align="center">305</td>
    <td rowspan="4" align="center"><img src="./images/Mask_2_applied.svg" alt="Image"/></td>
  </tr>
  <tr>
    <td align="center">Penalty 2</td>
    <td align="center">111</td>
  </tr>
  <tr>
    <td align="center">Penalty 3</td>
    <td align="center">0</td>
  </tr>
  <tr>
    <td align="center">Penalty 4</td>
    <td align="center">10</td>
  </tr>
   <tr>
    <td rowspan="4" align="center"><b>3</b></td>
    <td rowspan="4" align="center"><b>011</b></td>
    <td align="center">Penalty 1</td>
    <td align="center">157</td>
    <td rowspan="4" align="center">265</td>
    <td rowspan="4" align="center"><img src="./images/Mask_3_applied.svg" alt="Image"/></td>
  </tr>
  <tr>
    <td align="center">Penalty 2</td>
    <td align="center">108</td>
  </tr>
  <tr>
    <td align="center">Penalty 3</td>
    <td align="center">0</td>
  </tr>
  <tr>
    <td align="center">Penalty 4</td>
    <td align="center">0</td>
  </tr>
   <tr>
    <td rowspan="4" align="center"><b>4</b></td>
    <td rowspan="4" align="center"><b>100</b></td>
    <td align="center">Penalty 1</td>
    <td align="center">178</td>
    <td rowspan="4" align="center">381</td>
    <td rowspan="4" align="center"><img src="./images/Mask_4_applied.svg" alt="Image"/></td>
  </tr>
  <tr>
    <td align="center">Penalty 2</td>
    <td align="center">123</td>
  </tr>
  <tr>
    <td align="center">Penalty 3</td>
    <td align="center">80</td>
  </tr>
  <tr>
    <td align="center">Penalty 4</td>
    <td align="center">0</td>
  </tr>
   <tr>
    <td rowspan="4" align="center"><b>5</b></td>
    <td rowspan="4" align="center"><b>101</b></td>
    <td align="center">Penalty 1</td>
    <td align="center">178</td>
    <td rowspan="4" align="center">301</td>
    <td rowspan="4" align="center"><img src="./images/Mask_5_applied.svg" alt="Image"/></td>
  </tr>
  <tr>
    <td align="center">Penalty 2</td>
    <td align="center">123</td>
  </tr>
  <tr>
    <td align="center">Penalty 3</td>
    <td align="center">0</td>
  </tr>
  <tr>
    <td align="center">Penalty 4</td>
    <td align="center">0</td>
  </tr>
   <tr>
    <td rowspan="4" align="center"><b>6</b></td>
    <td rowspan="4" align="center"><b>110</b></td>
    <td align="center">Penalty 1</td>
    <td align="center">165</td>
    <td rowspan="4" align="center">249</td>
    <td rowspan="4" align="center"><img src="./images/Mask_6_applied.svg" alt="Image"/></td>
  </tr>
  <tr>
    <td align="center">Penalty 2</td>
    <td align="center">84</td>
  </tr>
  <tr>
    <td align="center">Penalty 3</td>
    <td align="center">0</td>
  </tr>
  <tr>
    <td align="center">Penalty 4</td>
    <td align="center">0</td>
  </tr>
   <tr>
    <td rowspan="4" align="center"><b>7</b></td>
    <td rowspan="4" align="center"><b>111</b></td>
    <td align="center">Penalty 1</td>
    <td align="center">176</td>
    <td rowspan="4" align="center">376</td>
    <td rowspan="4" align="center"><img src="./images/Mask_7_applied.svg" alt="Image"/></td>
  </tr>
  <tr>
    <td align="center">Penalty 2</td>
    <td align="center">120</td>
  </tr>
  <tr>
    <td align="center">Penalty 3</td>
    <td align="center">80</td>
  </tr>
  <tr>
    <td align="center">Penalty 4</td>
    <td align="center">0</td>
  </tr>
</tbody>
</table>

> [!IMPORTANT]
> When you applying the mask you will apply it on the original 2D matrix not on the masked one.
> Make clone of the orginal to evalute it with that you are not corrupting the orginal source

## Deterimation

The optimal choice is **Mask 6 (Binary `110`)**. It produced the lowest total penalty score of 249, ensuring the highest level of readability for scanning hardware.

> [!NOTE]
> Once the mask is chosen, its ID is hard-coded into the Format Information area of the QR code. This tells the scanner exactly which formula to use to "unmask" the data.