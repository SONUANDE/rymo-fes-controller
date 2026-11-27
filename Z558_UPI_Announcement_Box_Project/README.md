# Z-558 V2.1 Payment Announcement Box

This folder contains a photo-based functional analysis of the Walnut Medical Z-558 V2.1 board. It is a working reference package, not a recovered production schematic. The diagram is a block diagram only.

## Start here

- [Photo-based technical analysis](docs/technical_analysis.md)
- [Word technical notes](docs/Technical_Notes.docx)
- [High-level block diagram](diagrams/system_block_diagram.png)
- [Editable vector block diagram](diagrams/system_block_diagram.svg)
- [Brief bill of materials](docs/bom.md)
- [BOM spreadsheet file](docs/bom.csv)
- [Datasheet archive and source notes](datasheets/README.md)
- [Verification checklist](docs/verification_checklist.md)
- [Blank final report](reports/FINAL_REPORT.docx)

## Main findings

The photographs clearly show a SIMCom A7672S cellular module, a U3 device marked 8002A, a SIM holder, six tactile switches, USB-C, a likely battery connector, and a speaker connector. The device is consistent with a rechargeable cellular audio annunciator.

TP4056 is included because it was supplied as a design hint. Its marking is not readable in the photographs, so the board's actual charger is not confirmed. Small ICs and most passive values are also unresolved.

## Folder map

```text
docs/        Written analysis, BOM, and verification notes
diagrams/    Simple block diagram in PNG and SVG formats
datasheets/  Manufacturer PDFs and clearly labelled A7672S mirror copies
reports/     Empty final report placeholder for later work
```

## Scope

The notes distinguish readable board markings from functional guesses. They do not claim exact pin connections, component values, firmware behavior, UPI protocol, or a PCB duplicate. The block diagram shows likely function and signal flow only.

The report placeholder is intentionally blank. The technical notes are a separate working document that can be revised as measurements or clearer photographs become available.

## Git

This folder is initialized as a Git repository on the `main` branch. The files are currently uncommitted so they can be reviewed first. After reviewing, stage and commit them with:

```bash
git add .
git commit -m "Add Z-558 photo-based analysis package"
```

## Sources

Manufacturer and mirror URLs, document versions, and download provenance are listed in [datasheets/README.md](datasheets/README.md). The BOM includes both local copies and source links.
