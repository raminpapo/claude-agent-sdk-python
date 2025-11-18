# Documentation for claude-agent-sdk-python

This directory contains comprehensive auto-generated documentation for the repository.

## Organization

- **[index.md](index.md)** - Main documentation index
- **[comprehensive_book.md](comprehensive_book.md)** - Complete documentation in book format
- **[keywords.md](keywords.md)** - Global A-Z keyword index
- **[verification_report.md](verification_report.md)** - Generation report

## Per-File Documentation

Each source file has two documentation files:
- `<filename>_docs.md` - Complete documentation with source code
- `<filename>_kw.md` - Keyword index for the file

## Per-Folder Documentation

Each directory has three documentation files:
- `index.md` - Directory index and navigation
- `doc.md` - Narrative documentation
- `sub.md` - Keyword index for the directory

## Statistics

- **Files:** 60
- **Directories:** 11
- **Documentation Files:** 160
- **Generated:** 2025-11-18T23:14:28.490782Z
- **Commit:** `6f209075bc4a2991e53aae63991d949677c1e59f`

## How to Navigate

1. Start with [index.md](index.md) for the global overview
2. Browse [comprehensive_book.md](comprehensive_book.md) for sequential reading
3. Use [keywords.md](keywords.md) to find specific topics
4. Navigate directory indexes for detailed exploration

## Regeneration

To regenerate or update this documentation:

```bash
python scripts/generate_docs.py
```

The process is idempotent - running it multiple times on the same repository state
produces the same output.
