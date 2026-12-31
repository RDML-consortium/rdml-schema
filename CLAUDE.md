# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

`rdml-schema` (github.com/RDML-consortium/rdml-schema) is the specification of the RDML file format for qPCR data. It holds no code, so there is nothing to build or test. It is used as a git submodule at `schema/` inside `rdmlpython`, which is itself a submodule of `rdml-tools`. Submodule checkouts sit on a detached HEAD, so run `git checkout main` before committing here.

Contents:
- `RDML_v1_X_REC.xsd`: published schemas for v1.0 to v1.3, each with a `.png` diagram.
- `RDML_v1_4_CR.xsd`: the current Candidate Recommendation. New format work goes here.
- `changes_vA_to_vB.txt`: element-level changelog between versions. `changes_log.txt`: older revision history.
- `file_format_notes_*.txt`: rules that the XSD cannot express. These cover the zip container, encoding, separators and digital-PCR partition files.
- `RDES_v1_0_REC.txt` with its example `.tsv` files: the spreadsheet exchange format (RDES), which is separate from RDML.

## Format rules that are not in the XSD

- A `.rdml` (or `.rdm`) file is a pkzip archive that must contain `rdml_data.xml`. Software should also read plain uncompressed `.xml`. Third-party files in the archive must have names that start with the company name.
- The XML uses UTF-8, `\n` newlines and `.` as the decimal separator.
- Master elements (experimenter, documentation, dye, sample, target, thermalCyclingConditions) have unique `id` attributes and are referenced by id from elsewhere in the file. Ids are short, human-readable names that the user provides. Never generate random ids.
- When one field holds several values, separate them with `;` (for example, the exclusion reasons in `react/data/excl`). An element that is not set must be left out entirely. Do not write `false`.
- Raw fluorescence must not be baseline-corrected.
- Digital PCR partitions are stored in tab-separated files in a `partitions/` folder inside the zip. Each target gets a pair of columns: the value, then a score of `u`/`p`/`n`/`e`. Counts stay in the XML.

## Making schema changes

- Error corrections go into all affected versions, including the published `*_REC.xsd` files and their format notes. If that does not make sense in a case, ask the user first. New format work goes only into the current CR (`RDML_v1_4_CR.xsd`) and is recorded in `changes_v1.3_to_v1.4.txt`. Follow that file's existing style: list the type name, mark the change "New optional element", and describe the element, including its unit and the default value used when it is absent.
- These stricter rules exist only in v1.4, so that older files stay valid: no NaN, only -1.0 as not available, the `idType` pattern, required `name` and `id` in `xRefType`, and `fileNameType`. Do not add them to v1.0 to v1.3.
- A correction which is the same in all affected versions gets no changelog entry. If a changelog quotes the corrected text, change it there too.
- The schema texts explain what a field contains and, if there is one, the default when the field is absent. Calculations are allowed. They do not explain how RDML-Tools or `rdml.py` work.
- Do not use the attribute `default`, an empty element would be valid with it. Describe the default in the text.
- The default values of `nCopyFact`, `dyeConc` and `oligoConc` were determined empirically. The schema texts and `rdml.py` must use the same values.
- The CR is a draft: units, defaults, calculations and elements may change between drafts without a new version number or a changelog entry, as the unit of `dyeConc` (umol/l until March 2025, now nmol/l) and the calculation of `Ncopy` (rule of thumb until October 2024) did. Do not report or fix this in the schema; `linRegPCR()` in `rdml.py` only warns if `dyeConc` is implausibly low.
- The partition counts `pos`, `neg`, `undef` and `excl` in `partitionDataType` stay `xs:int`, even though negative counts are valid that way. Do not report or fix this.
- `volume` in `partitionsType` stays mandatory, and the schema does not describe how `conc` is calculated. Do not report or fix this.
- The schema does not say if the fluorescence in the digital PCR tables is compensated between the channels. Do not report or fix this.
- The content of `excl`, `excluded` and `note` is not restricted, `false` is valid. The texts explain it, do not add a pattern.
- `repeat` in `loopType` is the number of cycles minus 1. The example files in `rdmlpython` and RDML-Tools still contain the number of cycles. Do not report or fix this.
- RDES is a simple format: a sample has one sample type (2.7.1), although RDML allows one type per target. The Cq and Tm values in the example files only show the format. Do not report or fix this.
- RDES keeps its version v1.0.0 when rules are clarified, no new version number and no list of changes. Do not report or fix this.
- The description of `MD5Hash` and the strict `xs:any` in `thirdPartyExtensionsType` (only v1.0) stay as they are. Do not report or fix this.
- The diagrams of v1.0 to v1.3 show older texts and types, v1.4 has none yet. All five have to be created again from the final schemas.
- Order inside `xs:sequence` matters. `rdmlpython/rdml.py` keeps ordered lists of child tags that mirror each sequence (each class's `xmlkeys()`, plus `_getXMLDataType()` for `react/data` and `_getXMLPartitionDataType()` for partitions). It uses these lists to insert elements in a schema-valid position. A new or reordered element therefore also needs a change in `rdml.py`, along with its `migrate_version_*` methods.
- `rdml.py` loads these files by their exact filenames (`Rdml.validate()` / `Rdml.isvalid()`). Renaming a file, for example promoting `v1_4_CR` to `v1_4_REC`, breaks validation until `rdml.py` is updated too.
- To check a file against the schemas, use the parent library: `python3 rdml.py -v file.rdml`, run from the `rdmlpython` root.
