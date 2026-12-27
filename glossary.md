---
layout: default
title: Glossary
nav_order: 5
---

# Glossary

This glossary defines key terms used throughout the WFDB specification, software, and associated documentation.

---

### WFDB (Waveform Database)
A general term that refers to a set of open standards, file formats, and software for representing, storing, and analyzing physiologic waveform and annotation data. Originally developed at MIT by George B. Moody in 1989.

### WFDB Specification
The formal definition of the WFDB format: headers (`.hea`), signal files (`.dat`), and annotation files (`.atr`, `.ann`, etc.), maintained at [wfdb/wfdb-spec](https://github.com/wfdb/wfdb-spec).  

The specification describes how physiologic data and event annotations are stored, independent of any software implementation, and is the reference for WFDB software.

### WFDB Software
The collection of software tools, libraries, and applications that read, write, visualize, and process WFDB-formatted data.  

This includes WFDB C (the original C library and command-line tools), WFDB Python, and the WFDB Toolbox for MATLAB.

---

### AC-coupled Signal

A signal (e.g., ECG) for which only variations in level are significant. Baseline (DC offset) is removed prior to digitization.

### ADC (Analog-to-Digital Converter)

A device that converts continuous analog signals into discrete digital samples.

### ADC Resolution

The number of significant bits per sample produced by the ADC, determining the granularity of the digital representation.

### ADC Zero
The sample value that the ADC produces for an input in the middle of its range. For a bipolar ADC it is usually 0; for an 11-bit unipolar ADC, it is 1024.

### ADU (Analog-to-Digital Unit)
The native unit of a digital sample before conversion to physical units. Values are in integers corresponding to ADC output.

### AHA Format
A legacy annotation format originating from the American Heart Association (AHA) database standard.  
It uses fixed-length annotation records (16 bytes each). WFDB C can read it, but it is not part of the WFDB specification.

### Annotation
A label attached to a point in time in a record, identifying events like heartbeats, rhythm changes, or comments.

### Annotation File
A binary file (e.g., `.atr`, `.ann`) containing the annotations of one annotator for a record, named `<record name>.<annotator>`.

### Baseline
The sample value that corresponds to 0 physical units. If a header file does not give it, it is the ADC zero.

### Base Counter Value
The value of the counter (e.g., a tape counter) at frame 0, used for mapping counter values to time.

### Base Date
The date of the first frame of the record, written `DD/MM/YYYY` in a header file.

### Base Time
The time of day of the first frame of the record, written `HH:MM:SS` (24-hour clock, optionally with fractional seconds) in a header file.

### Channel
Another word for a signal: a single data stream within a record, such as an ECG lead or arterial blood pressure waveform.

### Counter Frequency
The number of counter ticks per second, used for records originally stored on analog media such as tape.

### Digital Signal
A signal after analog-to-digital conversion, consisting of discrete numerical samples.

### Format
The way a signal's samples are stored in its signal file, given by a number such as `16` or `212`. See [Signal Data Files](spec/signal-files).

### Frame
The samples of all signals over one sampling interval of the record. Most signals have one sample per frame; a signal with a higher sampling frequency has several.

### Gain
The ADC gain: the number of ADUs per physical unit, such as per millivolt or mmHg. A sample value is converted to physical units as (value − baseline) / gain.

### Header File
A text file (`<record name>.hea`) that describes a WFDB record and its signals, and names its signal files. It is written in the classic encoding or in JSON.

### JSON Header File
A header file written as a JSON object, with every field named, instead of in the classic encoding. Added in version 2.0.0 of the specification.

### Invalid Sample
A missing sample. Each format reserves one value, its most negative, to mark invalid samples.

### Layout Segment
The first segment of a variable-layout multi-segment record. It has a length of 0 and no samples, and lists the signals of the whole record with their gains and baselines.

### Multi-segment Record
A record composed of a sequence of single-segment records (segments), read one after the other. In a variable-layout record, segments can have different signals, and a layout segment lists all the signals of the record.

### Null Segment
A segment of a multi-segment record with a length but no record (written `~` in the header file). Its samples are invalid.

### Physical Signal
The reconstructed analog signal after scaling the digital samples by gain and baseline correction.

### Record
A continuous recording from a single subject, described by one header file, with its samples in zero or more signal files. Annotation files are associated with a record by name, but are not part of it.

### Record Archive
A ZIP file (`<record name>.wfdb`) that holds all the files of one record, stored uncompressed, so that the record can be shared as one file. Added in version 2.0.0 of the specification.

### Record Line
The first non-comment line of a header file, giving the record name, number of signals, sampling frequency and other properties of the whole record.

### Samples per Frame
The number of samples of a signal in each frame. A signal with more than one sample per frame has a higher sampling frequency than the record.

### Sampling Frequency (fs)
The number of frames per second, in hertz (Hz). A signal with one sample per frame has this sampling frequency; a signal with several samples per frame has a multiple of it.

### Segment
One of the single-segment records that make up a multi-segment record.

### Signal File
A binary file (e.g., `.dat`) containing waveform samples for one or more channels.

### Signal Name
The name of a signal, such as `MLII` or `ABP`, given at the end of its signal line. The WFDB Application Guide calls it the signal description.

### Signal Line
A line in the header file that describes one signal: its file name, format, gain, units, name and other fields.

### Units
The physical measurement units (e.g., millivolts, mmHg) associated with a signal, specified in the header file.

---

This site is intended to serve as a quick reference when working with WFDB-formatted data.  
The full technical definition of the format is the [WFDB specification](https://github.com/wfdb/wfdb-spec/blob/main/spec/README.md).

