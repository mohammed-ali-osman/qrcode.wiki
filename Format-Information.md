# QR Code Format Information & Error Correction

The **Format Information** is a 15-bit sequence that acts as the "master key"
for the QR scanner. It tells the scanner which **Error Correction Level** and
**Mask Pattern** were used. Because this data is vital, it is protected by its
own 10-bit error correction code (BCH) and placed in two locations for
redundancy.

---

## 1. The Data String

We begin by combining the Error Correction (EC) level and the Mask ID.

### Error Correction Bit Mapping

The QR standard uses a specific non-sequential mapping for EC levels. Do not use
standard binary counts; use this table:

| EC Level        | Bits (Binary) |
| :-------------- | :------------ |
| **L** (Low)     | `01`          |
| **M** (Medium)  | `00`          |
| **Q** (Quality) | `11`          |
| **H** (High)    | `10`          |

### Example Setup (Level Q + Mask 6)

- **EC Level (Q):** `11`
- **Mask ID (6):** `110`
- **Combined 5-bit string:** `11110`

---

## 2. Generating the 10-Bit BCH Remainder

To protect these 5 bits, we use a **BCH(15, 5)** algorithm. This generates 10
bits of error correction.

### The Generator Polynomial

The QR specification uses a fixed polynomial:
$x^{10} + x^8 + x^5 + x^4 + x^2 + x + 1$.\
In binary, this is: **`10100110111`**.

### The XOR Division (Modulo-2)

1. **Pad:** Add ten `0`s to the right of your 5-bit string (e.g., `11110` ->
   `111100000000000`).
2. **Align:** Place the 11-bit generator under the leftmost `1` of your string.
3. **XOR:** Perform the XOR operation and drop leading zeros.
4. **Repeat:** Slide the generator to the next `1` and XOR again until the
   remaining string is **10 bits or fewer**.

**Manual Trace for `11110`:**

```text
111100000000000
10100110111      <-- XOR
---------------
010101101110000
 10100110111     <-- XOR
 --------------
 00001011001000  <-- Remainder: 1011001000
```
### 3. Assembly and Safety Masking

#### Combine Data and Remainder
Take your original 5 bits and attach the 10-bit remainder:  
`11110` (Data) + `1011001000` (Remainder) = **`111101011001000`**

#### Apply the Safety Mask
XOR the 15-bit result with the standard **Safety Mask**: `101010000010010` (`0x5412`). This ensures the format area isn't mostly white modules, which helps the scanner stay locked on.

```text
111101011001000
101010000010010  <-- XOR
---------------
010111011011010  <-- Format String
```

| Component | Bits |
| :--- | :--- |
| **Raw 15-bit** | `111101011001000` |
| **Safety Mask** | `101010000010010` |
| **Final Format String** | **`010111011011010`** |

---

### 4. Grid Placement Rules

The 15-bit string is placed in **two separate areas** to ensure the QR code can still be read if one corner is damaged.

> [!IMPORTANT]  
> **The Timing Pattern Rule:** You must **never** overwrite Row 6 or Column 6. These are reserved for Timing Patterns. When placing format bits, if your coordinate hits index 6, you must "jump" over it to the next module.

#### Area 1: Around the Top-Left Finder
The bits wrap around the Top-Left finder pattern ($r, c$):
* **Bits 0–5:** `(8, 0)` to `(8, 5)`
* **Bit 6:** `(8, 7)` — *(Skip Column 6)*
* **Bit 7:** `(8, 8)`
* **Bit 8:** `(7, 8)`
* **Bits 9–14:** `(5, 8)` up to `(0, 8)` — *(Skip Row 6)*

<div align="center"><img src="./images/Format_coordinates.svg" alt="Image"/></div>

#### Area 2: Redundancy Split
* **Bottom-Left (Vertical):** Bits 0–6 are placed vertically next to the bottom-left finder.
* **Top-Right (Horizontal):** Bits 7–14 are placed horizontally under the top-right finder.

---

Before placing:

<div align="center"><img src="./images/Mask_6_applied.svg" alt="Image"/></div>

After placing:

<div align="center"><img src="./images/Filled.svg" alt="Image"/></div>

<details>
<summary>Here we finished our QR code and it's ready to scan, if it outputs "How are you?" then we did good job.</summary>
I am kidding don't panic 😂 it should output "HELLO WORLD" when you scan it.
</details>

---

as Matrix:

```ts
[
  [1, 1, 1, 1, 1, 1, 1, 0, 0, 0, 0, 1, 0, 0, 1, 1, 1, 1, 1, 1, 1],
  [1, 0, 0, 0, 0, 0, 1, 0, 1, 1, 0, 0, 1, 0, 1, 0, 0, 0, 0, 0, 1],
  [1, 0, 1, 1, 1, 0, 1, 0, 0, 1, 0, 1, 1, 0, 1, 0, 1, 1, 1, 0, 1],
  [1, 0, 1, 1, 1, 0, 1, 0, 1, 1, 1, 1, 1, 0, 1, 0, 1, 1, 1, 0, 1],
  [1, 0, 1, 1, 1, 0, 1, 0, 1, 1, 0, 1, 0, 0, 1, 0, 1, 1, 1, 0, 1],
  [1, 0, 0, 0, 0, 0, 1, 0, 0, 1, 0, 0, 1, 0, 1, 0, 0, 0, 0, 0, 1],
  [1, 1, 1, 1, 1, 1, 1, 0, 1, 0, 1, 0, 1, 0, 1, 1, 1, 1, 1, 1, 1],
  [0, 0, 0, 0, 0, 0, 0, 0, 1, 1, 0, 1, 1, 0, 0, 0, 0, 0, 0, 0, 0],
  [0, 1, 0, 1, 1, 1, 1, 0, 1, 1, 0, 0, 1, 1, 0, 1, 1, 1, 0, 1, 0],
  [1, 0, 1, 1, 1, 1, 0, 1, 0, 0, 0, 0, 1, 1, 1, 1, 0, 1, 1, 1, 0],
  [0, 0, 1, 0, 1, 0, 1, 1, 0, 0, 0, 1, 0, 0, 1, 1, 0, 0, 0, 0, 0],
  [1, 0, 1, 1, 0, 1, 0, 0, 0, 1, 0, 1, 1, 0, 0, 0, 1, 1, 0, 0, 0],
  [1, 1, 0, 1, 1, 1, 1, 1, 1, 1, 1, 0, 1, 1, 1, 0, 1, 1, 1, 1, 1],
  [0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0, 1, 0, 1, 0, 0, 0],
  [1, 1, 1, 1, 1, 1, 1, 0, 1, 1, 1, 0, 0, 1, 1, 0, 0, 1, 1, 1, 1],
  [1, 0, 0, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0, 1, 0, 0, 1, 0, 1, 1, 1],
  [1, 0, 1, 1, 1, 0, 1, 0, 1, 1, 0, 1, 0, 0, 1, 0, 0, 0, 1, 1, 1],
  [1, 0, 1, 1, 1, 0, 1, 0, 1, 0, 1, 1, 1, 0, 0, 0, 1, 0, 1, 0, 0],
  [1, 0, 1, 1, 1, 0, 1, 0, 0, 1, 0, 0, 0, 0, 1, 0, 0, 0, 0, 1, 1],
  [1, 0, 0, 0, 0, 0, 1, 0, 1, 1, 1, 0, 0, 1, 1, 1, 0, 0, 1, 1, 0],
  [1, 1, 1, 1, 1, 1, 1, 0, 0, 1, 0, 1, 0, 0, 0, 0, 0, 0, 0, 1, 0]
]
```

> [!NOTE]
> ### 1. The "Off-by-One" Trap
> When placing bits in **Area 2** (the redundancy area), remember that the coordinates are relative to the `size` of the QR code. For Version 1 (21x21), `size - 7` is index 14. Always use your `size` variable rather than hardcoding `21` so your code works for larger QR versions!
> ### 2. The Mysterious "Dark Module"
> Don't forget the **Dark Module** at `(4 * version + 9, 8)`. This module is always black and does not belong to the format string or the data. It’s a reference point for the scanner. In Version 1, it sits at `(13, 8)`.
> ### 3. Bit Direction Matters
> QR scanners read the format string from **Bit 14 down to Bit 0**. If your QR code looks perfect but won't scan, double-check that you haven't accidentally reversed your bit-string during placement.
> ### 4. Testing Your Work
> If you are testing this manually, try using **Mask 0** first. It has the simplest pattern logic. Once your QR code scans with Mask 0, move on to the more complex masks like the one used in this tutorial (Mask 6).