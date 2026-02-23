# QR Code Overview

## Introduction

A [QR Code][1] (Quick Response Code) is a two-dimensional matrix barcode capable of encoding structured data within a square grid of black and white modules.

The QR Code system was invented in 1994 by [Denso Wave][2], a subsidiary of Denso Corporation in Japan, and is standardized under ISO/IEC 18004.

Unlike one-dimensional barcodes, QR Codes:

- Store significantly more data
- Support multiple encoding modes
- Provide built-in error correction
- Can be scanned from any orientation (360° readability)

QR Codes are widely used in modern digital systems due to their robustness, flexibility, and high data density.

---

## Core Characteristics

A QR Code symbol consists of:

- Square modules arranged in a grid
- Functional patterns for detection and alignment
- Encoded data and error correction codewords
- Masking patterns to improve scan reliability

Each symbol is self-contained and can be decoded independently without external references.

---

## Data Capacity

QR Codes can encode:

- Numeric data
- Alphanumeric characters
- Binary data (Byte mode)
- Kanji characters (Shift JIS)

The total data capacity depends on:

- The selected QR Version (1–40)
- The error correction level (L, M, Q, H)
- The encoding mode used

Higher error correction reduces available data capacity but increases robustness.

> [!NOTE]
> The maximum theoretical capacity of a Version 40 QR Code at Level L is 7,089 numeric characters.

---

## Error Resilience

QR Codes include mandatory error correction based on the Reed–Solomon error correction algorithm defined in ISO/IEC 18004.

Depending on the selected level, a QR Code can recover approximately:

| Error correction levels |     Restoration Capacity     |
| ----------------------- | :--------------------------: |
| Level L (Low)           | ~7% of data can be restored  |
| Level M (Medium)        | ~15% of data can be restored |
| Level Q (Quartile)      | ~25% of data can be restored |
| Level H (High)          | ~30% of data can be restored |

This makes QR Codes highly reliable even when partially obscured or damaged.

---

## Typical Applications

QR Codes are used across many industries, including:

- Website linking
- Digital payments
- Authentication systems
- Ticketing and access control
- Product tracking
- Contact information sharing

Their platform-independent nature makes them ideal for both physical and digital workflows.

---

## Standards Compliance

The QR Code specification is defined by:

ISO/IEC 18004 — Information technology — Automatic identification and data capture techniques — QR Code bar code symbology specification.

This library implements the core elements defined by the standard, including encoding modes, error correction, masking, and symbol generation.

---

## Summary

QR Codes are a highly efficient, resilient, and versatile data encoding technology.

Understanding their structure and encoding process provides the foundation for implementing reliable QR generation systems, whether in browsers, Node.js, or embedded environments.

[1]: https://en.wikipedia.org/wiki/QR_code 
[2]: https://en.wikipedia.org/wiki/Denso#DENSO_Wave