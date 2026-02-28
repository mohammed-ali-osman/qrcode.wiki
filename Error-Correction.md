# Error Correction (Reed-Solomon)

QR codes utilize [**Reed-Solomon (RS) Error Correction**][1], a non-binary cyclic code. Unlike simple checksums, RS allows the decoder to not only detect errors but also **reconstruct** the original data bytes using advanced polynomial algebra over finite fields.

---

## 1. Mathematical Foundation: $\text{GF}(2^8)$

Standard arithmetic cannot be used for QR codes because calculations must stay within the range of a single byte (0–255). Instead, we use **Galois Field** arithmetic, specifically $\text{GF}(256)$.

### Characteristics of $\text{GF}(256)$
*   **Addition/Subtraction:** Both are performed using the bitwise **XOR** ($\oplus$) operator. 
*   **Primitive Polynomial:** $x^8 + x^4 + x^3 + x^2 + 1$ (Decimal 285).
*   **Multiplication:** Performed by adding the exponents of the field's generator ($\alpha=2$) using [Log and Anti-Log tables][2].
    *   $a \times b = \alpha^{(\log_{\alpha} a + \log_{\alpha} b) \pmod{255}}$

---

## 2. Generator Polynomials

To create error correction codewords, we define a **Generator Polynomial** $g(x)$. The degree of $g(x)$ is equal to the number of error correction codewords ($n$) required. For **Version 1-Q**, $n=13$.

The formula for $g(x)$ is:

$$g(x) = \prod_{i=0}^{n-1} (x - \alpha^i) = (x - \alpha^0)(x - \alpha^1) \dots (x - \alpha^{12})$$

---

## 3. The Encoding Process (Polynomial Division)

The error correction codewords are the **remainder** of a synthetic division between the message polynomial and the generator polynomial.

### The Algorithm
1.  **Message Polynomial $M(x)$:** Data codewords act as coefficients.
2.  **Degree Shifting:** Multiply $M(x)$ by $x^n$ (where $n=13$) to make space for the parity bytes.
3.  **Division:** Divide the shifted $M(x)$ by $g(x)$ using $\text{GF}(256)$ math.
4.  **Parity Generation:** The coefficients of the **remainder polynomial $R(x)$** are the Error Correction Codewords.

---

## 4. Walkthrough

In this example "HELLO WORLD" (Version 1-Q), we protect the **13 data codewords** of the "HELLO WORLD" payload with **13 error correction codewords**, [See table][3]

### 4.1 The "Sliding XOR" Logic
Achieving parity is done through a "Sliding Window" of XOR operations. We treat the **Generator Polynomial** as a mathematical mask.

1.  **Alignment:** We align the Generator under the first byte of our data (`32`).
2.  **Scaling:** We multiply the Generator by `32` in $\text{GF}(256)$ using Log tables.
3.  **Elimination:** We XOR the scaled Generator against our data. This forces the first byte (`32`) to become `0`.
4.  **Iteration:** We "slide" the window to the next non-zero byte and repeat the process 13 times.

### 4.2 The Results
After 13 rounds of elimination, the original data is "zeroed out," leaving only the remainder at the end of the bitstream.

*   **Input Data:** 
```text
[32, 91, 11, 120, 209, 114, 220, 77, 67, 64, 236, 17, 236]
```
*   **Generated Parity:** 
```text
[168, 72, 22, 82, 217, 54, 156, 0, 46, 15, 180, 122, 16]
```

### 4.3 Final Codeword Stream (Hexadecimal)

```text
[32, 91, 11, 120, 209, 114, 220, 77, 67, 64, 236, 17, 236, 168, 72, 22, 82, 217, 54, 156, 0, 46, 15, 180, 122, 16]
```

*   **Data:** Original "HELLO WORLD" message.
*   **Parity:** Reed-Solomon protection bytes.

---

## 5. Capacity And Correction Limit

The recovery capacity is defined by:

$$2e + k \le n$$

*   **$e$:** Errors (unknown location).
*   **$k$:** Erasures (known location, like a hole or logo).

In our **1-Q** example ($n=13$), the QR code can survive up to **6 full bytes of random damage** ($13 \div 2 = 6.5$).

---

> [!IMPORTANT]
> **Reed-Solomon Limitations:** While powerful, RS correction only works if the **Functional Patterns** and **Format Information** are readable. If the scanner cannot orient the grid, the mathematical recovery cannot begin.

[1]: https://en.wikipedia.org/wiki/Reed%E2%80%93Solomon_error_correction
[2]: https://github.com/mohammed-ali-osman/qrcode/blob/166df80af877c19a820885daf1c34ad403dd2ab8/src/ec/rs.ts#L18-L19
[3]: https://github.com/mohammed-ali-osman/qrcode/blob/166df80af877c19a820885daf1c34ad403dd2ab8/src/core/codeword.ts#L13-L257