# Repository Documentation

**Generated**: 2025-11-15
**Repository**: GraphRAG
**Commit**: fdb7e3835badc483f50605db476d8636aeea7156

---

## Overview

This directory contains comprehensive, automatically-generated documentation for the entire GraphRAG repository. Every file has been analyzed and documented with:

- Complete source code listings
- Detailed walkthroughs of structure and functionality
- Keyword extraction and indexing
- Related file references
- Performance and security notes

## Documentation Structure

### Per-File Documentation

For every file in the repository, you'll find two documentation files:

1. **`<filename>_docs.md`**: Comprehensive documentation including:
   - File metadata (path, size, type)
   - Complete source code
   - High-level overview
   - Detailed structural walkthrough
   - Usage examples
   - Performance and security notes
   - Related files
   - Testing information

2. **`<filename>_kw.md`**: Keyword index with:
   - Extracted keywords (classes, functions, constants, imports)
   - Descriptions and context
   - Links back to the documentation

### Per-Folder Documentation

Each folder contains three organizational files:

1. **`index.md`**: Directory listing with:
   - All files in the folder with links to their documentation
   - All subfolders with links to their indexes
   - File counts and statistics

2. **`doc.md`**: Narrative documentation with:
   - Folder purpose and overview
   - File type breakdown
   - Key concepts
   - Workflow information

3. **`sub.md`**: Merged keyword index with:
   - All keywords from files in this folder
   - Alphabetically organized (A-Z)
   - Cross-references to source files

### Global Documentation

The root `docs/` directory contains:

- **`index.md`**: Master index linking to all folder documentation
- **`keywords.md`**: Global keyword index across the entire repository (1,651 keywords)
- **`comprehensive_book.md`**: Complete documentation stitched into a single book
- **`manifest.json`**: Generation metadata and statistics
- **`verification_report.md`**: Validation report and processing status

## Navigation Guide

### Finding Documentation for a Specific File

1. Navigate to the folder where the file is located
2. Look for `<filename>_docs.md` and `<filename>_kw.md`
3. Or use the folder's `index.md` for direct links

Example:
- Source file: `graphrag/config/models/umap_config.py`
- Documentation: `docs/graphrag/config/models/umap_config.py_docs.md`
- Keywords: `docs/graphrag/config/models/umap_config.py_kw.md`

### Exploring by Topic or Keyword

1. Start with [`keywords.md`](keywords.md) for a global A-Z index
2. Or check a folder's `sub.md` for keywords in that area
3. Follow links to the relevant documentation files

### Understanding a Folder's Purpose

1. Navigate to the folder in `docs/`
2. Read `doc.md` for narrative context
3. Check `index.md` for the complete file listing
4. Review `sub.md` for a keyword overview

### Reading the Complete Documentation

See [`comprehensive_book.md`](comprehensive_book.md) for the entire repository documentation in a single, linear document.

## Statistics

- **Files Scanned**: 614
- **Files Documented**: 533 text files + 81 binary files
- **Documentation Files Created**: 1,228 (_docs.md + _kw.md for each file)
- **Folders Documented**: 167
- **Folder Documentation Files**: 501 (index.md + doc.md + sub.md for each)
- **Total Markdown Files**: 1,763
- **Keywords Extracted**: 9,491
- **Words Generated**: 388,047+
- **Total Size**: ~4.1 MB

## File Organization

```
docs/
├── README.md                    # This file
├── index.md                     # Master index
├── keywords.md                  # Global keyword index
├── comprehensive_book.md        # Complete documentation book
├── manifest.json                # Generation metadata
├── verification_report.md       # Validation report
├── doc.md                       # Root folder documentation
├── sub.md                       # Root folder keywords
├── <root_file>_docs.md         # Root-level file docs
├── <root_file>_kw.md           # Root-level file keywords
│
├── graphrag/                    # Module folders mirror source structure
│   ├── index.md
│   ├── doc.md
│   ├── sub.md
│   ├── <file>_docs.md
│   ├── <file>_kw.md
│   │
│   ├── config/
│   │   ├── index.md
│   │   ├── doc.md
│   │   ├── sub.md
│   │   ├── <file>_docs.md
│   │   └── ...
│   │
│   └── ...
│
├── tests/                       # Test documentation
│   └── ...
│
└── .internal/                   # Internal generation data
    ├── file_list.json
    ├── folders.json
    ├── progress.log
    └── stats_intermediate.json
```

## How to Use This Documentation

### For New Contributors

1. Start with [`index.md`](index.md) to understand the repository structure
2. Read folder `doc.md` files to understand each module's purpose
3. Use `_docs.md` files to understand individual file implementations
4. Check [`keywords.md`](keywords.md) to find where specific functionality is implemented

### For Code Review

1. Navigate to the changed file's `_docs.md`
2. Review the detailed walkthrough and structure
3. Check related files section for impact analysis
4. Review security and performance notes

### For Learning the Codebase

1. Read [`comprehensive_book.md`](comprehensive_book.md) linearly
2. Or navigate folder-by-folder using `index.md` -> `doc.md` -> file `_docs.md`
3. Use keyword indexes to trace concepts across the codebase

### For Finding Specific Code

1. Search [`keywords.md`](keywords.md) for the class/function/concept
2. Or use your editor's search across all `_docs.md` files
3. Follow the links to the detailed documentation

## Regeneration and Updates

### How This Was Generated

This documentation was generated by the Repository Book Generator, which:

1. **Scanned** the repository recursively
2. **Classified** files as text or binary
3. **Generated** comprehensive documentation for each file
4. **Extracted** keywords and created indexes
5. **Created** folder-level navigation and summaries
6. **Merged** everything into global indexes and a comprehensive book
7. **Validated** all links and computed checksums

### Updating the Documentation

To regenerate the documentation after code changes:

```bash
# Run the full generation pipeline
python3 generate_docs_full.py
python3 generate_docs_folders.py
```

The process is idempotent - running it multiple times on the same repository state produces identical output.

### Resuming from Interruption

The generator maintains progress logs in `.internal/progress.log`. In case of interruption, the logs show where processing stopped, though the current version regenerates from scratch each time.

## Verification

See [`verification_report.md`](verification_report.md) for:

- Processing status and errors
- Binary file listings
- Link validation results
- File checksums

All checksums are stored in [`manifest.json`](manifest.json) for integrity verification.

## Design Principles

This documentation follows these principles:

1. **Truth-first**: No fabricated content - everything is extracted from actual source
2. **Deterministic**: Same input always produces same output
3. **Verifiable**: Checksums and validation reports ensure integrity
4. **Comprehensive**: Every file is documented, no exceptions
5. **Navigable**: Multiple indexes and cross-references for easy exploration
6. **Link-safe**: All internal links are relative and validated

## Technical Details

- **Generator Version**: 1.0.0
- **Generated**: 2025-11-15T12:46:49 - 12:49:10 (≈2.5 minutes)
- **Python Version**: 3.x
- **Dependencies**: Standard library only (os, json, hashlib, pathlib, re, subprocess)

## Support

For questions or issues with this documentation:

1. Check [`manifest.json`](manifest.json) for generation metadata
2. Review [`verification_report.md`](verification_report.md) for known issues
3. Consult the generator scripts: `generate_docs_full.py` and `generate_docs_folders.py`

---

**Start your exploration**: [Master Index](index.md) | [Global Keywords](keywords.md) | [Complete Book](comprehensive_book.md)

---

*This documentation was automatically generated by the Repository Book Generator v1.0.0*
