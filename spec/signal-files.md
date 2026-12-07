---
layout: default
title: Signal Data Files
parent: WFDB Format Specification
nav_order: 3
---

# WFDB Signal Data Files

WFDB signal files contain the samples of one or more signals, usually in a compact binary format. The record's **header file** (`.hea`) names the signal file of each signal, and gives its format.

The formal definition is [Signal Files](https://github.com/wfdb/wfdb-spec/blob/main/spec/encodings/signal-files.md) in the WFDB specification.

---

## Formats

Each signal is stored in one of these formats. Samples are signed integers unless stated otherwise.

| Format | Description |
|:-------|:------------|
| 0 | No signal file: every sample is missing. Used for the layout segment of a variable-layout record. |
| 8 | First differences, as signed 8-bit integers. The header gives the initial value. |
| 16 | 16-bit integers, little-endian. |
| 24 | 24-bit integers, little-endian. |
| 32 | 32-bit integers, little-endian. |
| 61 | 16-bit integers, big-endian. |
| 80 | 8-bit offset binary (unsigned 8-bit, subtract 128 to recover). |
| 160 | 16-bit offset binary (unsigned 16-bit, subtract 32,768 to recover). |
| 212 | 12-bit samples, two in 3 bytes. Common in PhysioNet databases. |
| 310 | 10-bit samples, three in 4 bytes. |
| 311 | 10-bit samples, three in 4 bytes, packed differently from 310. |
| 508, 516, 524 | FLAC compressed, with 8, 16, or 24 bits per sample. |

---

## Commonly Used Formats

- **Format 16** is simple and widely supported: each sample is a 16-bit integer, little-endian.
- **Format 212** is compact: two 12-bit samples are packed into three bytes. Many PhysioNet records use it.
- **Formats 508, 516 and 524** use lossless [FLAC](https://xiph.org/flac/) compression, in which each signal in the file is one FLAC channel.

---

## Signals in One File

When several signals share a file, their samples are interleaved frame by frame. For each frame, the file holds the samples of each signal in order, with as many consecutive samples of a signal as its samples per frame. For two signals with one sample per frame:

```
frame 0, signal 0
frame 0, signal 1
frame 1, signal 0
frame 1, signal 1
...
```

If signal 1 had two samples per frame, each frame would hold one sample of signal 0 followed by two of signal 1. See [Layout](https://github.com/wfdb/wfdb-spec/blob/main/spec/encodings/signal-files.md#layout).

---

## Missing Samples

Each format reserves its most negative value to mark a missing (invalid) sample: for example, −32768 in format 16, and −2048 in format 212. Software treats these values as missing, not as sample values. Format 8 cannot store missing samples. See [Invalid Samples](https://github.com/wfdb/wfdb-spec/blob/main/spec/encodings/signal-files.md#invalid-samples).

---

## Important Notes

- **Scaling:**  
  Sample values are converted to physical units (e.g., millivolts) as (value − baseline) / gain, using the baseline and ADC gain in the header file.

- **FLAC formats:**  
  A FLAC signal file holds at most 8 signals, and all of its signals must have the same samples per frame.

---

## Summary

To correctly interpret a WFDB signal file:

- Read the record's **header file** to find each signal's file and format.
- Decode the samples according to the format, treating the reserved values as missing.
- Convert the sample values to physical units using the gain and baseline.
