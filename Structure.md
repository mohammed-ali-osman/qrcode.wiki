# QR Code Symbol Structure and Layout

A QR (Quick Response) code is a two-dimensional matrix barcode consisting of black and white modules (pixels) arranged in a square grid. The structure is governed by the **ISO/IEC 18004** standard.

<div align = "center"> <img src= "images/components.svg" alt= "components"/></div>

---

## 1. Functional Patterns
Functional patterns are mandatory areas that **do not contain encoded data**. They are used by scanners to locate and orient the symbol. These areas are **never** altered by data masking.

*   **Finder Patterns:** The three large "eye" structures at the top-left, top-right, and bottom-left corners. They allow the scanner to identify the QR code and its orientation.

<div align = "center"> <img src= "images/Symbol_1_finder.svg" alt= "version 1 finder pattern"/> <img src= "images/Symbol_7_finder.svg" alt= "version 7 finder pattern"/></div>

*   **Separators:** One-module wide white spaces that surround the Finder Patterns to distinguish them from the data areas.

<div align = "center"> <img src= "images/Symbol_1_separator.svg" alt= "version 1 separator pattern"/> <img src= "images/Symbol_7_separator.svg" alt= "version 7 separator pattern"/></div>

*   **Timing Patterns:** A single row and column of alternating black and white modules connecting the Finder Patterns. These help the scanner determine the size of the module grid.

<div align = "center"> <img src= "images/Symbol_1_timing.svg" alt= "version 1 timing pattern"/> <img src= "images/Symbol_7_timing.svg" alt= "version 7 timing pattern"/></div>

*   **Alignment Patterns:** Smaller squares found in Version 2 and higher. They ensure the code can be read even if it is distorted (e.g., printed on a curved surface).

<div align = "center"> <img src= "images/Symbol_2_alignment.svg" alt= "version 1 alignment pattern"/> <img src= "images/Symbol_7_alignment.svg" alt= "version 7 alignment pattern"/></div>

*   **Quiet Zone:** A mandatory buffer of empty space (typically 4 modules wide) surrounding the entire QR code.

> [!NOTE]
> Notice that we used version 2 in alignment pattern section due to version 1 limits. version 1 doesn't have any alignment patterns.

---

## 2. Encoding Region
This area contains the actual information, including metadata about the QR code itself. The **Data and Error Correction** sections within this region are subject to masking.


| Component | Description | Image|
| :--- | :--- |:---|
| **Format Information** | Contains the Error Correction Level (L, M, Q, H) and the Mask Pattern used. Stored near the Finder Patterns. |![format](images/Symbol_7_format.svg)|
| **Version Information** | Only present in Version 7 and higher. It specifies the grid size. |![version](images/Symbol_7_version.svg)|
| **Data and Error Correction** | The primary area for the payload. Uses **Reed-Solomon** error correction to allow readability even if the code is partially damaged. |![Data and Error correction region](images/Symbol_7_placed.svg)|

> [!NOTE]
> Version information is included when the version is $$version == 7 || version > 7$$

---

## 3. Versioning and Grid Size
The size of a QR code is defined by its "Version." The formula for the number of modules per side is:

$$Modules = ((Version - 1) \times 4) + 21$$


| Version | Grid Size (Modules) | Max Data Capacity (Approx) |
| :--- | :--- | :--- |
| **1** | $21 \times 21$ | 25 characters |
| **2** | $25 \times 25$ | 47 characters |
| **10** | $57 \times 57$ | 271 characters |
| **40** | $177 \times 177$ | 2,953 characters |

> [!IMPORTANT]
> **Layout vs. Masking:** The masking process only evaluates the Encoding Region. It identifies the best pattern to avoid scanner confusion while ensuring the Functional Patterns remain perfectly intact for detection.
