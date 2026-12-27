---
layout: default
title: Overview
parent: WFDB Format Specification
nav_order: 1
---

# Overview of the WFDB File Structure

{: .important }
> A WFDB (Waveform Database) record typically consists of **multiple related files** that together define a physiologic signal recording and its annotations.

The formal definition is [Records](https://github.com/wfdb/wfdb-spec/blob/main/spec/model/records.md) in the WFDB specification.

The key file types are:

| File Type | Typical Extension | Description |
|:----------|:------------------|:------------|
| Header file | `.hea` | Describes the overall recording and each signal’s properties, as text or as JSON. |
| Signal file | `.dat`, `.bin`, `.16`, etc. | Contains the actual waveform sample data. |
| Annotation file (optional) | `.atr`, `.ann`, etc. | Contains event markers, labels, or comments aligned to the signal timeline. |

---

## How the Files Work Together

- The **header file** (`.hea`) is the starting point. It specifies the record’s name, sampling frequency, signal files, gain settings, and other metadata.
- The **signal files** store the waveform data, often in a binary-encoded format. Each signal may have its own file, or multiple signals may share a file.
- **Annotation files** are optional and provide time-stamped events, such as heartbeat labels, rhythm changes, or clinical comments.

The files are kept together in the same directory. The header file is named after the record (`<record name>.hea`), and annotation files are associated with the record by name (`<record name>.<annotator>`). Signal files are usually named after the record too, but the header file can give them any name.

For example, for a record named `100`, the typical files might be:

```
100.hea    (header file)
100.dat    (signal data file)
100.atr    (annotation file)
```

---

## Record Archives

A record can also be kept in a single file, a **record archive**: a ZIP file named `<record name>.wfdb` that holds the record's header file, its signal files and, optionally, its annotation files. For record `100`, `100.wfdb` would contain `100.hea`, `100.dat` and `100.atr`.

- The files inside are the same as when the record is kept in a directory, all at the top level of the archive.
- The files are stored uncompressed, so software can read part of a signal file, such as a few seconds of a long recording, without reading the rest of the archive. This also works over HTTP, for an archive on a web server that supports range requests.
- An archive holds one record. For a multi-segment record, it also holds the header and signal files of every segment.

Record archives were added in version 2.0.0 of the specification, so older software, including WFDB C 10.7, does not read them. See [Record Archives](https://github.com/wfdb/wfdb-spec/blob/main/spec/encodings/record-archives.md).

---

## Multi-Segment Records

Some WFDB records are **multi-segment**. The main header file lists a sequence of segments, each of which is an ordinary single-segment record with its own header and signal files. Software reads the segments one after the other, as continuous signals.

- In a **fixed layout**, every segment has the same signals.
- In a **variable layout**, segments can have different signals, in different orders, with different gains. The first segment, the **layout segment**, has a length of 0 and lists all the signals of the record. Segments with no record (`~`), called **null segments**, mark gaps.

Multi-segment records allow long recordings to be split into several files, and signals to change during a recording. See [Multi-segment Records](https://github.com/wfdb/wfdb-spec/blob/main/spec/model/multi-segment-records.md).

---

## Summary

To fully read or analyze a WFDB recording, you need:

- The **header file** (`.hea`),
- The associated **signal files** (e.g., `.dat`),
- And optionally, any **annotation files** (e.g., `.atr`),

either in one directory, or together in a record archive (`.wfdb`).

Each file provides a piece of the complete information needed to reconstruct the signals and their clinical context.
