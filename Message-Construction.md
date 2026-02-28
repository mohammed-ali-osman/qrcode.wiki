# Message Construction (Structure Final Message)

Message Construction is the final "packaging" phase. Before bits are placed onto the QR grid, they must be organized into a specific sequence. For larger QR versions, this involves **interleaving** data from multiple blocks to maximize the symbol's resistance to physical damage.

---

## 1. Block Splitting
Depending on the [QR Version and Error Correction Level][1], data is subdivided into one or more **Reed-Solomon blocks**.

*   **Version 1:** Consists of only **1 Block**.
*   **Larger Versions:** Data is split into multiple blocks (e.g., Version 5-H requires 4 blocks).
*   **Rule:** If a version requires multiple blocks, the data codewords are distributed as evenly as possible across them.

---

## 2. Interleaving Logic
Interleaving is a "shuffling" process. Instead of placing all bytes of Block 1 followed by Block 2, we weave them together. This ensures that if a portion of the QR code is destroyed, the damage is spread across multiple blocks rather than wiping out a single one entirely.

### 2.1 Data Interleaving
We take the **first byte** of every block, then the **second byte** of every block, and so on.
*   **Block 1:** $D_{1,1}, D_{1,2}, D_{1,3} \dots$
*   **Block 2:** $D_{2,1}, D_{2,2}, D_{2,3} \dots$
*   **Result:** $D_{1,1}, D_{2,1}, D_{1,2}, D_{2,2} \dots$

### 2.2 Error Correction Interleaving
After all data bytes are interleaved, the **Error Correction (EC) bytes** are interleaved separately in the same way and appended to the end.
*   **Final Sequence:** `[Interleaved Data Blocks]` + `[Interleaved EC Blocks]`

---

## 3. Remainder Bits
The total capacity of a QR matrix (e.g., $21 \times 21$ for Version 1) does not always perfectly align with the number of 8-bit codewords. After the interleaved codewords are placed, there may be a few empty modules left over.

*   **Definition:** These are **Remainder Bits** (all set to `0`).
*   **Quantity:** Depending on the version, there are typically 0, 3, or 7 remainder bits.
*   **Function:** They fill the final gaps in the [Encoding Region](https://www.qrcode.com) so the bitstream perfectly matches the grid size.

---

## 4. Walkthrough: Version 1-Q Example
In our **Version 1-Q** "HELLO WORLD" example, the structure is simplified because it contains only **1 Block**.

1.  **Data Block (13 bytes):** `20 5B 0B 78 D1 72 DC 4D 43 40 EC 11 EC`
2.  **EC Block (13 bytes):** `A8 48 16 52 D9 36 9C 00 2E 0F B4 7A 10`
3.  **Interleaving:** Since there is only one block, the order remains unchanged.
4.  **Remainder Bits:** Version 1 has **0 remainder bits**.

### Final Constructed Bitstream (Decimal):

```text
[32, 91, 11, 120, 209, 114, 220, 77, 67, 64, 236, 17, 236, 168, 72, 22, 82, 217, 54, 156, 0, 46, 15, 180, 122, 16]
```

[1]: https://github.com/mohammed-ali-osman/qrcode/blob/166df80af877c19a820885daf1c34ad403dd2ab8/src/core/codeword.ts#L13-L257