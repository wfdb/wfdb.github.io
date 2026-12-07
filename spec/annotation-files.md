---
layout: default
title: Annotation Files
parent: WFDB Format Specification
nav_order: 4
---

# WFDB Annotation Files

Annotation files contain **labels attached to points in time** in a record, such as heartbeat labels, rhythm changes, and comments. A record can have any number of annotation files, each written by one **annotator** (a person or a program), and named `<record name>.<annotator>`, such as `100.atr`.

Annotation files are not part of the record: they can be added or removed without changing its header or signal files.

The formal definitions are [Annotations](https://github.com/wfdb/wfdb-spec/blob/main/spec/model/annotations.md) and [Annotation Files](https://github.com/wfdb/wfdb-spec/blob/main/spec/encodings/annotation-files.md) in the WFDB specification.

---

## Annotation Fields

Each annotation has a **time** (in samples from the start of the record) and a **type**, such as `N` for a normal beat. It can also have a **subtype**, a **channel**, a **number**, and **auxiliary information**: text such as a rhythm label.

---

## How Annotations Are Stored

The annotation file format is binary and compact, averaging slightly over two bytes per annotation. It is a sequence of 16-bit little-endian words. In each word, the six most significant bits are a code (`A`), and the other ten bits are a number (`I`):

- For an annotation, `A` is its type (1 to 49), and `I` is the time since the previous annotation, in samples.
- Some codes have special meanings:

| Code | Meaning | Notes |
|:-----|:--------|:------|
| `SKIP (59)` | Long time difference | Comes before an annotation word. A signed 32-bit time difference follows, for gaps over 1023 samples or going back in time. |
| `NUM (60)` | Number | Follows an annotation word. Sets its number, which otherwise stays that of the previous annotation. |
| `SUB (61)` | Subtype | Follows an annotation word. Sets its subtype, which is otherwise 0. |
| `CHN (62)` | Channel | Follows an annotation word. Sets its channel, which otherwise stays that of the previous annotation. |
| `AUX (63)` | Auxiliary information | Follows an annotation word. `I` bytes of text follow. |
| `A = 0, I = 0` | End of file | No more annotations. |

An annotation file can also start with **definitions**: its time resolution, and custom annotation types with their mnemonics and descriptions.

---

## Other Annotation Formats

The format above is the WFDB annotation file format. It has sometimes been called "MIT format", a term that should no longer be used.

WFDB C can also read and write annotations in the legacy AHA format, which uses fixed 16-byte records. The AHA format is not part of the WFDB specification.
