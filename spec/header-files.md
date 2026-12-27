---
layout: default
title: Header Files
parent: WFDB Format Specification
nav_order: 2
---

# WFDB Header Files

Each WFDB record has a **header file** (`<record name>.hea`) that describes the record and its signals, and names the signal files that hold the samples. Header files are text, and are needed to interpret the signal files.

A header file can be written in either of two encodings: the classic encoding described on this page, or [JSON](#json-header-files). Both describe the same fields.

The formal definition is [Header Files](https://github.com/wfdb/wfdb-spec/blob/main/spec/encodings/header-files.md) in the WFDB specification.

---

## Structure of a Header File

A header file contains:

- A **record line** (the first line that is not a comment), describing the whole record.
- One **signal line** for each signal (or, for a multi-segment record, one **segment line** for each segment).
- Optionally, **comment lines** (beginning with `#`).

Fields are separated by spaces or tabs, except where noted. Header files are encoded in UTF-8, but should use only ASCII characters and keep lines to at most 255 bytes, since older software does not read anything else. See [Structure](https://github.com/wfdb/wfdb-spec/blob/main/spec/encodings/header-files.md#structure).

---

## Record Line

The first non-comment line is the **record line**, which provides metadata about the overall record. It includes:

| Field | Description |
|:------|:-----------|
| Record name | Identifier for the record: up to 50 letters, digits, underscores and hyphens, not starting with a hyphen. See [Record names](https://github.com/wfdb/wfdb-spec/blob/main/spec/model/records.md#record-names). |
| Number of segments (optional) | If present, appended as `/n`. Indicates a multi-segment record. |
| Number of signals | Number of signals described in the header. |
| Sampling frequency (optional) | Frames per second. For a signal with one sample per frame, this is its samples per second. Defaults to 250 if omitted. |
| Counter frequency (optional) | Secondary clock frequency, separated from sampling frequency by a `/`. |
| Base counter value (optional) | Offset value for counter, enclosed in parentheses. |
| Number of frames (optional) | The length of the record, in frames. Also called the number of samples per signal. |
| Base time (optional) | Time of day of the first frame (`HH:MM:SS`, optionally with fractional seconds such as `16:57:00.250`). |
| Base date (optional) | Date of the first frame (`DD/MM/YYYY`). |

See [Record Line](https://github.com/wfdb/wfdb-spec/blob/main/spec/encodings/header-files.md#record-line) for the exact syntax.

### Examples

**Basic header (uniform sampling frequency):**
record 100 from the [MIT-BIH database](https://www.physionet.org/content/mitdb)
```text
100 2 360 650000
```

- `100`: Record name (must match the filename prefix).
- `2`: Number of signals in the record.
- `360`: Sampling frequency in Hz.
- `650000`: Number of frames (here, the number of samples of each signal).

**Multi-frequency header (unique sampling rates per channel):**

```text
12345 3 62.5 625 12:00:00 30/01/1989
```

- `12345`: Record name (must match the filename prefix).
- `3`: Number of signals in the record.
- `62.5`: Sampling frequency: 62.5 frames per second.
- `625`: Number of frames (10 seconds).
- `12:00:00`: Base time.
- `30/01/1989`: Base date.

---

## Signal Lines

Each signal has its own line following the record line (for single-segment records). Fields are listed below; see [Signal Lines](https://github.com/wfdb/wfdb-spec/blob/main/spec/encodings/header-files.md#signal-lines) for the exact syntax, and [Signals](https://github.com/wfdb/wfdb-spec/blob/main/spec/model/signals.md) for what each field means and its value when not given.

| Field | Description |
|:------|:------------|
| File name | Name of the file containing signal data. |
| Format | Integer code describing how signal data is encoded (e.g., `16` for 16-bit integers). |
| Samples per frame (optional) | Number of samples of the signal in each frame (if not 1), after `x`. |
| Skew (optional) | Number of samples of the signal in the file before frame 0, after `:`. |
| Byte offset (optional) | Number of bytes at the start of the signal file before the first sample, after `+`. |
| ADC gain (optional) | ADC units per physical unit (e.g., per millivolt). A gain of 0 means the signal is uncalibrated. |
| Baseline (optional) | Sample value that corresponds to 0 physical units, in parentheses after the gain. Defaults to the ADC zero. |
| Units (optional) | Physical units (e.g., `mV`), after the gain and a `/`. Defaults to `mV`. |
| ADC resolution (optional) | Resolution of the ADC, in bits. 0, or no value, means the default for the format. |
| ADC zero (optional) | Sample value for an input in the middle of the ADC's range. Usually 0. |
| Initial value (optional) | Value of the first sample, used by format 8, which stores differences. |
| Checksum (optional) | Sum of the signal's samples, modulo 65536, as a signed 16-bit integer, for verification. |
| Block size (optional) | Block size in bytes, for files that must be read in fixed blocks. Usually 0. |
| Name (optional) | The signal's name, such as `MLII` or `ABP`. It is the rest of the line, and can contain spaces. The WFDB Application Guide calls it the signal description. |

### Examples

**Basic header (uniform sampling frequency):**
record 100 from the [MIT-BIH database](https://www.physionet.org/content/mitdb)
```text
100.dat 212 200 11 1024 995 -22131 0 MLII
100.dat 212 200 11 1024 1011 20052 0 V5
```

- `100.dat`: File name of the signal file.
- `212`: Format of the samples (12-bit, two samples in 3 bytes).
- `200`: ADC gain (i.e. number of digital values per physical unit). 
- `11`: ADC resolution (bits).
- `1024`: ADC zero. No baseline is given, so the baseline is also 1024, and no units, so the units are millivolts.
- `995`, `1011`: Initial values.
- `-22131`, `20052`: Checksums.
- `0`: Block size.
- `MLII`, `V5`: Signal names (here, ECG leads).

**Multi-frequency header (unique sampling rates per channel):**
```text
12345.dat 16x4 200/μV 12 0 0 2178 0 ECG
12345.dat 16x2 16/mmHg 12 0 0 3497 0 ICP
12345.dat 16x1 2500/Ohm 12 0 0 1366 0 RESP
```

- `12345.dat`: File name of the signal file.
- `16`: Format of the samples (16-bit integers).
- `x4`,`x2`,`x1`: 4, 2, and 1 samples per frame. The ECG signal has `625 * 4 = 2500` samples (250 per second), the ICP signal 1250, and the RESP signal 625.
- `200/μV`, `16/mmHg`, `2500/Ohm`: ADC gain (i.e., number of digital values per physical unit).
- `12`: ADC resolution (bits).
- `0`: ADC zero.
- `0`: Initial value.
- `2178`, `3497`, `1366`: Checksums.
- `0`: Block size.
- `ECG`, `ICP`, `RESP`: Signal names.

---

## Comments and Info Strings

- Any line whose first character (after spaces or tabs) is `#` is a comment line.
- Comment lines after the last signal line, with the `#` at the start of the line, are **info strings**: the record's comments, often information about the subject or recording.
- Software may ignore other comment lines.

See [Comment Lines](https://github.com/wfdb/wfdb-spec/blob/main/spec/encodings/header-files.md#comment-lines).

---

## JSON Header Files

Since version 2.0.0, the specification also allows a header file to be written in JSON. A JSON header file has the same name, `<record name>.hea`, and starts with `{`, which is how software tells the two encodings apart. Every field is named, so JSON headers can be read and checked with standard tools, against the specification's [JSON Schema](https://github.com/wfdb/wfdb-spec/blob/main/spec/schemas/header-2.0.schema.json).

Record 100 of the MIT-BIH Arrhythmia Database, with the header

```text
100 2 360 650000
100.dat 212 200 11 1024 995 -22131 0 MLII
100.dat 212 200 11 1024 1011 20052 0 V5
# 69 M 1085 1629 x1
# Aldomet, Inderal
```

has this JSON header:

```json
{
  "wfdb_version": "2.0",
  "record_name": "100",
  "sampling_frequency": 360,
  "number_of_frames": 650000,
  "files": [
    {
      "name": "100.dat",
      "format": 212,
      "block_size": 0,
      "signals": [
        {
          "name": "MLII",
          "adc_gain": 200,
          "baseline": 1024,
          "units": "mV",
          "adc_resolution": 11,
          "adc_zero": 1024,
          "initial_value": 995,
          "checksum": -22131
        },
        {
          "name": "V5",
          "adc_gain": 200,
          "baseline": 1024,
          "units": "mV",
          "adc_resolution": 11,
          "adc_zero": 1024,
          "initial_value": 1011,
          "checksum": 20052
        }
      ]
    }
  ],
  "comments": [
    " 69 M 1085 1629 x1",
    " Aldomet, Inderal"
  ]
}
```

- `wfdb_version` is the version of the specification that the header follows.
- Signals are grouped by the signal file that holds them, in `files`.
- A comment is all the text after the `#`, so here each starts with a space.

Either encoding can be converted to the other without changing the record. Older software, including WFDB C 10.7 and WFDB Python 6, reads only the classic encoding. See [JSON Header Files](https://github.com/wfdb/wfdb-spec/blob/main/spec/encodings/header-files-json.md).

---

## Notes

- A header file may describe signals stored in multiple files or multiple signals in a single file.
- Fields like sampling frequency, counter frequency, and base time/date improve time-aligned analysis but are optional.
- The signal formats are described in [Signal Data Files](signal-files).
- Multi-segment records have segment lines instead of signal lines. See [Segment Lines](https://github.com/wfdb/wfdb-spec/blob/main/spec/encodings/header-files.md#segment-lines) and [Multi-segment Records](https://github.com/wfdb/wfdb-spec/blob/main/spec/model/multi-segment-records.md).
