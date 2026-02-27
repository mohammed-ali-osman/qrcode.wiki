# Data Encoding in QR Codes

Data encoding is the process of converting raw characters (like a URL or text) into a sequence of binary bits. The QR standard optimizes this by using different "modes" depending on the input characters.

---

## 1. Encoding Modes

Every QR code begins with a **Mode Indicator** (a 4-bit prefix), which tells the scanner which character set is used for decoding.


| Mode           | Mode Indicator | Character Set                         | Storage Efficiency                        |
|:--------------|:--------------|:--------------------------------------|:-----------------------------------------|
| **Numeric**    | `0001`         | 0, 1, 2, 3, 4, 5, 6, 7, 8, 9          | **High** (3 digits per 10 bits)           |
| **Alphanumeric**| `0010`         | 0-9, A-Z, Space, `$ % * + - . / :`     | **Medium** (2 chars per 11 bits)          |
| **Byte**        | `0100`         | [ISO/IEC 8859-1][1] (Default) or UTF-8 | **Low** (1 char per 8 bits)               |
| **Kanji**       | `1000`         | [Shift JIS][2] [X 0208][3]             | **Specialized** (1 char per 13 bits)      |

---

## 2. Encoding Process

### A. Numeric Mode (The "Triple" Method)
Numbers are grouped into sets of three. Each triplet is treated as a number from 000 to 999 and converted to a **10-bit** binary value.

*   **Example**: For "8675"
    1.  **Group 1 (867):** $867 \rightarrow 1101100011_2$ (10 bits)
    2.  **Group 2 (5):** $5 \rightarrow 0101_2$ (4 bits)
*   **Example**: For "86"
    1.  **Group 1 (86):** $86 \rightarrow 1010110_2$ (7 bits)
*   **Rule:** 
    *   3 digits = 10 bits
    *   2 digits = 7 bits
    *   1 digit = 4 bits

### B. Alphanumeric Mode (The "Base 45" Method)
Characters are paired. The first character's value is multiplied by 45 and added to the second. [See table values][5]
*   **Formula:** $Value = (V_1 \times 45) + V_2$
*   **Example**: For **"AC-42"** (Values: A=10, C=12, -=41, 4=4, 2=2)
    1.  **Pair 1 (AC):** $(10 \times 45) + 12 = 462 \rightarrow \mathbf{00111001110}$ (11 bits)
    2.  **Pair 2 (-4):** $(41 \times 45) + 4 = 1849 \rightarrow \mathbf{11100111001}$ (11 bits)
    3.  **Single 3 (2):** $2 \rightarrow \mathbf{000010}$ (6 bits)

### C. Byte Mode
Each character is converted to its 8-bit hex value.
*   **Example**: For "Hi"
    1.  `H` (ASCII 72) $\rightarrow 01001000_2$
    2.  `i` (ASCII 105) $\rightarrow 01101001_2$

### D. Kanji Mode (Shift JIS)
This mode is designed for Japanese characters. It compresses 2-byte Shift JIS characters into **13 bits**.
*   **The Math:** 
    1.  For characters in range `0x8140` to `0x9FFC`: Subtract `0x8140`.
    2.  For characters in range `0xE040` to `0xEBBF`: Subtract `0xC140`.
    3.  Multiply the high byte by `0xC0` and add the low byte.
*   **Example**: For the character "点" (`0x9342`)
    1.  $0x9342 - 0x8140 = 0x1202$
    2.  $(0x12 \times 0xC0) + 0x02 = 0x0D82$
    3.  $0x0D82 \rightarrow 0110110000010_2$ (13 bits)

---

## 3. Padding and Termination

If the data stream is shorter than the total capacity of the QR version, "filler" is added to ensure the scanner reads a complete symbol.

1.  **Terminator**: A sequence of up to four `0000` is added to signal the end of data.
2.  **Byte Alignment**: Extra `0`s are added until the bitstream length is a multiple of 8.
3.  **Padding Bytes**: Two specific bytes are repeated to fill remaining space:
    *   `11101100` (0xEC)
    *   `00010001` (0x11)

> [!NOTE] 
> This padding ensures the [Reed-Solomon Error Correction][4] blocks are fully populated, allowing the math to detect and fix errors correctly.

---

## 4. Final Bitstream

Structure for **"HELLO WORLD"** (Version 1, Alphanumeric, Q):

### 4.1 Steps

Characters: H, E, L, L, O, (Space), W, O, R, L, D
```text
Values: (17, 14, 21, 24, 36, 32, 27, 13)
```

*   **Pair 1 (HE):** $(17 \times 45) + 14 = 779 \rightarrow \mathbf{01100001011}$ (11 bits)
*   **Pair 2 (LL):** $(21 \times 45) + 21 = 966 \rightarrow \mathbf{01111000110}$ (11 bits)
*   **Pair 3 (O ):** $(24 \times 45) + 36 = 1116 \rightarrow \mathbf{10001011100}$ (11 bits)
*   **Pair 4 (WO):** $(32 \times 45) + 24 = 1464 \rightarrow \mathbf{10110111000}$ (11 bits)
*   **Pair 5 (RL):** $(27 \times 45) + 21 = 1236 \rightarrow \mathbf{10011010100}$ (11 bits)
*   **Single 6 (D):** $13 \rightarrow \mathbf{001101}$ (6 bits)  

| Mode Indicator | Character Count | Encoded Data | Terminator | Padding (if needed) |
| :--- | :--- | :--- | :--- | :--- |
| `0010` | `000000101` | `01100001011 01111000110 10001011100 10110111000 10011010100 001101` | `0000` | `11101100 00010001 ...` |

---

bitstream:

```text
00100000 01011011 00001011 01111000 11010001 01110010 11011100 01001101 01000011 01000000 11101100 00010001 11101100
```

---

[1]: https://en.wikipedia.org/wiki/ISO/IEC_8859-1
[2]: https://en.wikipedia.org/wiki/Shift_JIS
[3]: https://en.wikipedia.org/wiki/JIS_X_0208
[4]: https://en.wikipedia.org/wiki/Reed%E2%80%93Solomon_error_correction
[5]: https://github.com/mohammed-ali-osman/qrcode/blob/main/src/core/constants.ts#L6919
