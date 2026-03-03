# QR Code Version Information

For larger QR codes (**Version 7 and higher**), the scanner needs a dedicated block of data to verify the grid size. This **Version Information** is an 18-bit sequence generated using a **BCH(18, 6)** algorithm (a shortened binary Golay code). It consists of the 6-bit Version number and 12 bits of error correction to ensure the symbol can be identified even if partially damaged.

---

## 1. The Data String

Unlike format information, which combines two variables (EC and Mask), Version Information is simply the binary representation of the Version number itself, padded to 6 bits.

### Example Setup (Version 7)

- **Version:** `7`
- **6-bit Binary String:** `000111`

---

## 2. Generating the 12-Bit BCH Remainder

To ensure the scanner can read the version even if the code is distorted, we use a **BCH(18, 6)** algorithm (sometimes referred to as a Golay code).

### The Generator Polynomial

The QR specification uses a specific 13-bit generator polynomial for versioning:
$x^{12} + x^{11} + x^{10} + x^9 + x^8 + x^5 + x^2 + 1$  
In binary, this is: **`1111100100101`**.

### The XOR Division (Modulo-2)

1. **Pad:** Add twelve `0`s to the right of your 6-bit string (e.g., `000111` -> `000111000000000000`).
2. **Align:** Place the 13-bit generator under the leftmost `1` of your string.
3. **XOR:** Perform the division against the 13-bit generator.
4. **Repeat:** Slide the generator to the next `1` and XOR again until the remaining string is **12 bits or fewer**.



**Manual Trace for Version 7 (`000111`):**

```text
   000111000000000000
      1111100100101      <-- XOR
      ---------------
      0000011001010000
           1111100100101 <-- XOR
           -------------
           0011001001010 <-- Remainder: 110010010100
```

### 3. Assembly (No Masking)

#### Combine Version and Remainder
Attach the 12-bit remainder to your 6-bit version string.  
**Note:** Unlike Format Information, Version Information **is NOT XORed** with a safety mask.

`000111` (Version) + `110010010100` (Remainder) = **`000111110010010100`**

| Component | Bits |
| :--- | :--- |
| **Version (6-bit)** | `000111` |
| **BCH Remainder (12-bit)** | `110010010100` |
| **Final 18-bit String** | **`000111110010010100`** |

---

### 4. Grid Placement Rules

Version Information is placed in **two separate blocks**. These only appear in QR codes **Version 7 through 40**.



#### Area 1: Above the Bottom-Left Finder
Located in the 6x3 area above the bottom-left separator.
* **Rows:** `size - 11` down to `size - 9`
* **Columns:** `0` to `5`

#### Area 2: Left of the Top-Right Finder
Located in the 3x6 area to the left of the top-right separator.
* **Rows:** `0` to `5`
* **Columns:** `size - 11` down to `size - 9`

<div align="center"><img src="./images/Version_7_placement.svg" alt="Image"/></div>
<div align="center"><img src="./images/Version_coordinates.svg" alt="Image"/></div>

---

<details>
<summary>Wait, where is Version 1 to 6?</summary>
If you are making a Version 1 through 6 QR code, you don't need this chapter! The scanner already knows the version by counting the modules. This is only for the "Big Boys" (Version 7+).
</details>