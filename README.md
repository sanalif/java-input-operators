# Java input operators

Java introductory coursework collecting student details and demonstrating arithmetic, boolean expressions, and numeric conversions.

## Coursework identity

Original repository: `sanalif/105223004_Modul2`. This README retains the original assignment identifier. Repository name: `java-input-operators`.

## Features

- Console collection of name, student ID, age, and height
- Arithmetic and relational/logical expression output
- Widening int-to-double and narrowing double-to-int conversion

## Source map

- `Mahasiswa.java`

## Requirements

- JDK with javac and java; exact supported version is not specified
- Java standard library only; no external library imports found

## Installation and run status

No installation or run procedure has been verified for this snapshot. Executable setup commands are intentionally withheld from this draft. Review the requirements and known limitations first; an isolated build or preview is needed before publishing a tested procedure.

## Known limitations and review findings

- Numeric input is read without validation or recovery, so non-numeric input can terminate the program (Mahasiswa.java:13-16).
- Age and height accept unrealistic/negative values; height conversion truncates decimals (Mahasiswa.java:13-16,34).
- No project-specific README is supplied.
- No automated tests or build-tool manifest are present in the collected snapshot.

## Suggested follow-up (not implemented)

- Validate numeric ranges and handle input mismatch explicitly.
- Document truncation as part of the numeric-conversion lesson.
- Add project-specific setup notes and focused tests while retaining the original assignment identifier.

## Review scope and evidence

Static review of the downloaded default-branch snapshot only; no commit-history scan, dependency installation, compilation, or runtime execution was performed. No source files or remote repositories were modified.

- `Mahasiswa.java:5-22`
- `Mahasiswa.java:26-35`

## Attribution and licensing

This is documentation for the existing coursework in `sanalif/105223004_Modul2`; it does not assert new authorship or relicense the code. No license file was present in the collected snapshot. No license changes are proposed or applied; confirm reuse permissions with the owner.
## Repository identity

Current repository: `sanalif/java-input-operators`. Original repository identifier: `105223004_Modul2`. The original coursework context and contribution history are retained.
