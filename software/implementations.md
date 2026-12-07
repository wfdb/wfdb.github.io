---
layout: default
title: Overview
parent: WFDB Software Implementations
nav_order: 1
---

# Overview of the WFDB Software Implementations

{: .important }
> There are several WFDB software implementations. They include:

| Implementation | Description |
|:--------------|:------------|
| **[WFDB C](c)** | The original implementation: a C library and more than 70 command-line tools for reading, writing, processing and analyzing WFDB records. |
| **[WFDB Python](python)** | A Python library for reading, writing, processing and plotting WFDB records, which works with NumPy and the rest of the Python ecosystem. |
| **[WFDB Toolbox for MATLAB](matlab)** | MATLAB and Octave functions that wrap WFDB C. No longer actively maintained. |

---

# Specification Support

The [WFDB specification](https://github.com/wfdb/wfdb-spec) includes test records: small WFDB records, each with the values that a reader should produce from it. Implementations are tested against them, and [IMPLEMENTATIONS.md](https://github.com/wfdb/wfdb-spec/blob/main/IMPLEMENTATIONS.md) shows, feature by feature, which parts of the specification each one reads as specified. It is updated every week from the latest release of each implementation.

To add another implementation to the report, see [Adapters](https://github.com/wfdb/wfdb-spec/blob/main/tests/adapters/README.md).
