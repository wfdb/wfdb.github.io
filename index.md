---
layout: default
title: Home
nav_order: 1
---

# Waveform Database (WFDB) Project

Welcome to the website for the **Waveform Database (WFDB)** project.

{: .important }
> WFDB defines a set of open standards and software tools for the storage, sharing, and analysis of physiologic signal and annotation data. It has been widely used for decades to support biomedical research, clinical studies, and education.

---

## What is WFDB?

At its core, **WFDB** provides:

- A **format specification** for representing digitized signals and event annotations.
- **Software libraries and tools** for reading, writing, processing, and visualizing waveform data.
- A foundation for many of the databases hosted on [PhysioNet](https://physionet.org/).

Originally developed at MIT by **George B. Moody** in 1989, WFDB continues to evolve through the efforts of the open biomedical data community.

---

## Key Resources

- [WFDB Specification](https://github.com/wfdb/wfdb-spec/blob/main/spec/README.md)  
  The formal definition of the WFDB format: what a record contains, and how its header, signal and annotation files are written. It is the reference for all WFDB software. The current version, [2.0.0](https://github.com/wfdb/wfdb-spec/releases/tag/v2.0.0), adds header files in JSON and single-file record archives. To cite it, use [10.5281/zenodo.25547459](https://doi.org/10.5281/zenodo.25547459), which always resolves to the latest version.

- [Introduction to the WFDB Format](spec/file-structure)  
  Learn how WFDB records are organized across header, signal, and annotation files, with examples.

- [WFDB Software](software/)  
  Explore WFDB C, WFDB Python and the WFDB Toolbox for MATLAB, and see how each reads the specification's test records.

- [WFDB Working Group](working-group)  
  Meet the contributors who help maintain and improve the WFDB standards.

- [Glossary](glossary)  
  Quick reference for key WFDB terms and concepts.

This site is intended to serve as a quick reference when working with WFDB-formatted data.
The full technical definition of the format is the [WFDB specification](https://github.com/wfdb/wfdb-spec/blob/main/spec/README.md), which replaces the descriptions of the format in the [WFDB Programmer's Guide](https://physionet.org/physiotools/wpg/) and [WFDB Applications Guide](https://physionet.org/physiotools/wag/).

---

## Get Involved

The WFDB project is maintained by volunteers and collaborators. We welcome contributions, feedback, and suggestions for improving the specification and tools.

If you would like to get involved, please [contact us](https://physionet.org/about/#contact_us), [open an issue on GitHub](https://github.com/wfdb/wfdb.github.io/issues), or join the [discussions on the specification](https://github.com/wfdb/wfdb-spec/discussions).

---

## Acknowledgments

The WFDB project builds on decades of work by George B. Moody, Roger G. Mark, and the broader research community.  We thank all contributors who have helped shape and maintain WFDB standards and tools.
