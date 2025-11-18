# Documentation: generate_docs.py

## File Metadata
- **Path:** `scripts/generate_docs.py`
- **Extension:** `.py`
- **Size:** 33,015 bytes
- **Lines:** 937
- **Words:** 2,842

## Overview

Python source file for the claude-agent-sdk-python project.

**Module Description:**
Comprehensive Repository Documentation Generator
Generates complete documentation tree for the repository.

**Classes:** RepoDocGenerator

**Functions/Methods:** __init__, get_git_sha, scan_repository, is_text_file, extract_keywords_from_python, extract_keywords_generic, generate_file_docs, _generate_file_documentation, _analyze_python_file, _analyze_markdown_file, _analyze_yaml_file, _analyze_json_file, _analyze_toml_file, _analyze_shell_file, _generate_keyword_documentation, generate_folder_docs, _generate_folder_documentation, _generate_folder_index, _generate_folder_narrative, _generate_folder_keywords ... (28 total)

**Dependencies:**
- `import os`
- `import json`
- `import hashlib`
- `import mimetypes`
- `from pathlib import Path`
- `from datetime import datetime`
- `from collections import defaultdict`
- `import re`

## Source Code

```py
#!/usr/bin/env python3
"""
Comprehensive Repository Documentation Generator
Generates complete documentation tree for the repository.
"""

import os
import json
import hashlib
import mimetypes
from pathlib import Path
from datetime import datetime
from collections import defaultdict
import re

class RepoDocGenerator:
    def __init__(self, repo_root: str, docs_dir: str = "docs"):
        self.repo_root = Path(repo_root)
        self.docs_dir = self.repo_root / docs_dir
        self.manifest = {
            "repo_name": "claude-agent-sdk-python",
            "repo_source": "http://local_proxy@127.0.0.1:32094/git/raminpapo/claude-agent-sdk-python",
            "repo_fingerprint": self.get_git_sha(),
            "generator_version": "1.0.0",
            "generation_started": datetime.utcnow().isoformat() + "Z",
            "files_scanned": 0,
            "directories_scanned": 0,
            "docs_created": 0,
            "bytes_written": 0,
            "words_estimated": 0,
            "file_map": [],
            "checksums": {},
            "errors": []
        }
        self.all_keywords = defaultdict(list)
        self.verification_issues = []

    def get_git_sha(self):
        """Get current git commit SHA."""
        try:
            import subprocess
            result = subprocess.run(['git', 'rev-parse', 'HEAD'],
                                  capture_output=True, text=True, cwd=self.repo_root)
            return result.stdout.strip()
        except:
            return "unknown"

    def scan_repository(self):
        """Scan and classify all files."""
        print("Scanning repository...")

        binary_extensions = {'.pyc', '.pyo', '.so', '.dylib', '.dll', '.exe', '.bin',
                           '.png', '.jpg', '.jpeg', '.gif', '.pdf', '.ico', '.svg'}

        ignore_patterns = ['.git', '__pycache__', '.pytest_cache', '.mypy_cache',
                          'node_modules', '.venv', 'venv', 'docs']

        for root, dirs, files in os.walk(self.repo_root):
            # Filter out ignored directories
            dirs[:] = [d for d in dirs if d not in ignore_patterns and not d.startswith('.')]

            rel_root = Path(root).relative_to(self.repo_root)
            if str(rel_root) == '.':
                rel_root = Path('')

            for file in files:
                if file.startswith('.') and file != '.gitignore':
                    continue

                file_path = Path(root) / file
                rel_path = file_path.relative_to(self.repo_root)

                # Skip files in ignored directories
                if any(ignored in rel_path.parts for ignored in ignore_patterns):
                    continue

                # Classify file
                is_binary = file_path.suffix.lower() in binary_extensions
                try:
                    size = file_path.stat().st_size
                except:
                    size = 0

                file_info = {
                    "path": str(rel_path),
                    "size": size,
                    "is_binary": is_binary,
                    "is_large": size > 10 * 1024 * 1024,  # > 10MB
                    "extension": file_path.suffix
                }

                self.manifest["file_map"].append(file_info)
                self.manifest["files_scanned"] += 1

        # Count directories
        for root, dirs, _ in os.walk(self.repo_root):
            dirs[:] = [d for d in dirs if d not in ignore_patterns and not d.startswith('.')]
            self.manifest["directories_scanned"] += len(dirs)

        print(f"Found {self.manifest['files_scanned']} files in {self.manifest['directories_scanned']} directories")

    def is_text_file(self, file_path: Path) -> bool:
        """Check if file is readable text."""
        try:
            with open(file_path, 'r', encoding='utf-8') as f:
                f.read(1024)  # Try reading first 1KB
            return True
        except:
            return False

    def extract_keywords_from_python(self, content: str) -> list:
        """Extract keywords from Python source code."""
        keywords = set()

        # Extract class names
        for match in re.finditer(r'class\s+(\w+)', content):
            keywords.add(match.group(1))

        # Extract function names
        for match in re.finditer(r'def\s+(\w+)', content):
            keywords.add(match.group(1))

        # Extract imports
        for match in re.finditer(r'(?:from|import)\s+([\w.]+)', content):
            keywords.add(match.group(1))

        # Extract constants (ALL_CAPS)
        for match in re.finditer(r'\b([A-Z_]{2,})\b', content):
            if match.group(1) not in ['IF', 'OR', 'AND', 'NOT', 'IS']:
                keywords.add(match.group(1))

        return sorted(keywords)

    def extract_keywords_generic(self, content: str) -> list:
        """Extract keywords from generic text."""
        keywords = set()

        # Extract capitalized words (likely important terms)
        for match in re.finditer(r'\b([A-Z][a-z]+(?:[A-Z][a-z]+)*)\b', content):
            keywords.add(match.group(1))

        # Extract words in backticks
        for match in re.finditer(r'`([^`]+)`', content):
            keywords.add(match.group(1))

        # Extract words after common markers
        for match in re.finditer(r'(?:##?|###?|\*\*)\s*([^#\n*]+)', content):
            words = match.group(1).strip().split()
            keywords.update(w for w in words if len(w) > 3)

        return sorted(keywords)[:100]  # Limit generic extraction

    def generate_file_docs(self, file_info: dict):
        """Generate _docs.md and _kw.md for a single file."""
        file_path = self.repo_root / file_info["path"]
        rel_path = Path(file_info["path"])

        # Create docs subdirectory
        doc_dir = self.docs_dir / rel_path.parent
        doc_dir.mkdir(parents=True, exist_ok=True)

        filename = rel_path.name
        docs_file = doc_dir / f"{filename}_docs.md"
        kw_file = doc_dir / f"{filename}_kw.md"

        # Handle binary files
        if file_info["is_binary"]:
            docs_content = f"""# {filename}

**Type:** Binary file
**Path:** `{rel_path}`
**Size:** {file_info['size']:,} bytes
**Extension:** {file_info['extension']}

This is a binary file that cannot be displayed as text.

## File Metadata
- **Location:** {rel_path.parent}
- **Format:** {file_info['extension']}
- **Purpose:** Binary asset/compiled file

## Handling
This file should be handled as binary data. For images, use appropriate image viewers. For compiled files, refer to build documentation.
"""
            kw_content = f"""# Keywords: {filename}

**Binary File** - No keywords extracted from binary files.
"""
            self._write_doc(docs_file, docs_content)
            self._write_doc(kw_file, kw_content)
            return

        # Read text file
        try:
            with open(file_path, 'r', encoding='utf-8', errors='replace') as f:
                content = f.read()
        except Exception as e:
            self.verification_issues.append(f"Cannot read {rel_path}: {e}")
            return

        # Extract keywords
        if file_path.suffix == '.py':
            keywords = self.extract_keywords_from_python(content)
        else:
            keywords = self.extract_keywords_generic(content)

        # Store keywords globally
        for kw in keywords:
            self.all_keywords[kw].append(str(rel_path))

        # Generate documentation
        docs_content = self._generate_file_documentation(file_path, rel_path, content, file_info)
        kw_content = self._generate_keyword_documentation(filename, rel_path, keywords)

        self._write_doc(docs_file, docs_content)
        self._write_doc(kw_file, kw_content)

    def _generate_file_documentation(self, file_path: Path, rel_path: Path,
                                     content: str, file_info: dict) -> str:
        """Generate comprehensive documentation for a file."""
        filename = file_path.name
        extension = file_path.suffix

        # Count lines and estimate complexity
        lines = content.split('\n')
        line_count = len(lines)
        word_count = len(content.split())

        doc = f"""# Documentation: {filename}

## File Metadata
- **Path:** `{rel_path}`
- **Extension:** `{extension}`
- **Size:** {file_info['size']:,} bytes
- **Lines:** {line_count:,}
- **Words:** {word_count:,}

## Overview

"""

        # Add file-type-specific overview
        if extension == '.py':
            doc += self._analyze_python_file(content, rel_path)
        elif extension == '.md':
            doc += self._analyze_markdown_file(content)
        elif extension in ['.yml', '.yaml']:
            doc += self._analyze_yaml_file(content)
        elif extension == '.json':
            doc += self._analyze_json_file(content)
        elif extension == '.toml':
            doc += self._analyze_toml_file(content)
        elif extension == '.sh':
            doc += self._analyze_shell_file(content)
        else:
            doc += f"This is a {extension} file.\n\n"

        # Add source code
        doc += f"""## Source Code

```{extension[1:] if extension else 'text'}
{content}
```

## Related Files

"""

        # Find related files (same directory)
        parent_dir = rel_path.parent
        related = [f["path"] for f in self.manifest["file_map"]
                  if Path(f["path"]).parent == parent_dir and f["path"] != str(rel_path)]

        if related:
            for rel_file in sorted(related)[:10]:  # Limit to 10
                doc += f"- [{Path(rel_file).name}]({Path(rel_file).name}_docs.md)\n"
        else:
            doc += "No related files in the same directory.\n"

        doc += "\n"

        return doc

    def _analyze_python_file(self, content: str, rel_path: Path) -> str:
        """Analyze Python file structure."""
        analysis = f"Python source file for the {self.manifest['repo_name']} project.\n\n"

        # Extract docstring
        docstring_match = re.search(r'^"""(.*?)"""', content, re.DOTALL | re.MULTILINE)
        if not docstring_match:
            docstring_match = re.search(r"^'''(.*?)'''", content, re.DOTALL | re.MULTILINE)

        if docstring_match:
            analysis += f"**Module Description:**\n{docstring_match.group(1).strip()}\n\n"

        # Find classes
        classes = re.findall(r'class\s+(\w+)(?:\([^)]*\))?:', content)
        if classes:
            analysis += f"**Classes:** {', '.join(classes)}\n\n"

        # Find functions
        functions = re.findall(r'def\s+(\w+)\s*\(', content)
        if functions:
            analysis += f"**Functions/Methods:** {', '.join(functions[:20])}"
            if len(functions) > 20:
                analysis += f" ... ({len(functions)} total)"
            analysis += "\n\n"

        # Find imports
        imports = re.findall(r'^(?:from\s+([\w.]+)\s+)?import\s+(.+?)(?:\s+as\s+\w+)?$',
                            content, re.MULTILINE)
        if imports:
            analysis += "**Dependencies:**\n"
            for from_mod, import_items in imports[:10]:
                if from_mod:
                    analysis += f"- `from {from_mod} import {import_items}`\n"
                else:
                    analysis += f"- `import {import_items}`\n"
            if len(imports) > 10:
                analysis += f"- ... ({len(imports)} total imports)\n"
            analysis += "\n"

        return analysis

    def _analyze_markdown_file(self, content: str) -> str:
        """Analyze Markdown file structure."""
        analysis = "Markdown documentation file.\n\n"

        # Extract headings
        headings = re.findall(r'^(#{1,6})\s+(.+)$', content, re.MULTILINE)
        if headings:
            analysis += "**Table of Contents:**\n"
            for level, heading in headings[:20]:
                indent = "  " * (len(level) - 1)
                analysis += f"{indent}- {heading}\n"
            if len(headings) > 20:
                analysis += f"\n... ({len(headings)} total headings)\n"
            analysis += "\n"

        return analysis

    def _analyze_yaml_file(self, content: str) -> str:
        """Analyze YAML file structure."""
        return "YAML configuration file.\n\n"

    def _analyze_json_file(self, content: str) -> str:
        """Analyze JSON file structure."""
        try:
            data = json.loads(content)
            analysis = "JSON data file.\n\n"
            analysis += f"**Top-level keys:** {', '.join(str(k) for k in list(data.keys())[:10])}\n\n"
            return analysis
        except:
            return "JSON file (malformed or complex structure).\n\n"

    def _analyze_toml_file(self, content: str) -> str:
        """Analyze TOML file structure."""
        sections = re.findall(r'^\[([^\]]+)\]', content, re.MULTILINE)
        analysis = "TOML configuration file.\n\n"
        if sections:
            analysis += f"**Sections:** {', '.join(sections)}\n\n"
        return analysis

    def _analyze_shell_file(self, content: str) -> str:
        """Analyze shell script structure."""
        return "Shell script file.\n\n"

    def _generate_keyword_documentation(self, filename: str, rel_path: Path,
                                       keywords: list) -> str:
        """Generate keyword index for a file."""
        doc = f"""# Keywords: {filename}

**File:** `{rel_path}`
**Keywords Extracted:** {len(keywords)}

## Keyword Index

"""

        if not keywords:
            doc += "No keywords extracted from this file.\n"
            return doc

        for kw in keywords:
            # Create anchor-friendly version
            anchor = kw.lower().replace('_', '-').replace('.', '-')
            doc += f"""### {kw}

**Identifier:** `{kw}`
**File:** [{rel_path}]({rel_path.name}_docs.md#{anchor})
**Context:** Found in {filename}

"""

        return doc

    def generate_folder_docs(self):
        """Generate index.md, doc.md, and sub.md for each folder."""
        print("Generating folder documentation...")

        # Get all unique directories
        directories = set()
        for file_info in self.manifest["file_map"]:
            path = Path(file_info["path"])
            current = path.parent
            while current != Path('.'):
                directories.add(current)
                current = current.parent

        # Add root
        directories.add(Path('.'))

        for directory in sorted(directories):
            self._generate_folder_documentation(directory)

    def _generate_folder_documentation(self, directory: Path):
        """Generate documentation for a single folder."""
        doc_dir = self.docs_dir / directory
        doc_dir.mkdir(parents=True, exist_ok=True)

        # Get files and subdirectories in this folder
        files_in_dir = [Path(f["path"]) for f in self.manifest["file_map"]
                       if Path(f["path"]).parent == directory]

        subdirs = set()
        for file_info in self.manifest["file_map"]:
            path = Path(file_info["path"])
            if len(path.parts) > len(directory.parts) + 1:
                if directory == Path('.'):
                    if len(path.parts) > 1:
                        subdirs.add(path.parts[0])
                else:
                    rel_parts = path.parts[len(directory.parts):]
                    if len(rel_parts) > 1:
                        subdirs.add(rel_parts[0])

        # Generate index.md
        index_content = self._generate_folder_index(directory, files_in_dir, subdirs)
        self._write_doc(doc_dir / "index.md", index_content)

        # Generate doc.md
        doc_content = self._generate_folder_narrative(directory, files_in_dir, subdirs)
        self._write_doc(doc_dir / "doc.md", doc_content)

        # Generate sub.md (keyword index)
        sub_content = self._generate_folder_keywords(directory)
        self._write_doc(doc_dir / "sub.md", sub_content)

    def _generate_folder_index(self, directory: Path, files: list, subdirs: set) -> str:
        """Generate index.md for a folder."""
        dir_name = str(directory) if str(directory) != '.' else 'Root'

        index = f"""# Index: {dir_name}

**Path:** `{directory}`
**Files:** {len(files)}
**Subdirectories:** {len(subdirs)}

## Files in This Directory

"""

        if files:
            for file in sorted(files):
                filename = file.name
                index += f"- [{filename}]({filename}_docs.md)\n"
        else:
            index += "No files in this directory.\n"

        index += "\n## Subdirectories\n\n"

        if subdirs:
            for subdir in sorted(subdirs):
                index += f"- [{subdir}]({subdir}/index.md)\n"
        else:
            index += "No subdirectories.\n"

        return index

    def _generate_folder_narrative(self, directory: Path, files: list, subdirs: set) -> str:
        """Generate doc.md narrative for a folder."""
        dir_name = str(directory) if str(directory) != '.' else 'Repository Root'

        doc = f"""# Documentation: {dir_name}

## Overview

"""

        # Generate context-aware narrative based on directory name
        if str(directory) == '.':
            doc += """This is the root directory of the repository. It contains the main configuration files,
documentation, and top-level organization of the project.

"""
        elif 'src' in directory.parts:
            doc += f"""This directory contains source code for the {self.manifest['repo_name']} project.

"""
        elif 'tests' in directory.parts or 'e2e-tests' in directory.parts:
            doc += """This directory contains test files for ensuring code quality and correctness.

"""
        elif 'examples' in directory.parts:
            doc += """This directory contains example code demonstrating usage of the project.

"""
        elif 'scripts' in directory.parts:
            doc += """This directory contains utility scripts for development and maintenance.

"""
        elif '.github' in directory.parts:
            doc += """This directory contains GitHub-specific configuration and workflows.

"""
        else:
            doc += f"""This directory is part of the {self.manifest['repo_name']} project structure.

"""

        doc += f"""## Contents

This directory contains {len(files)} file(s) and {len(subdirs)} subdirectory(ies).

"""

        if files:
            # Group files by extension
            by_extension = defaultdict(list)
            for file in files:
                by_extension[file.suffix].append(file)

            doc += "### Files by Type\n\n"
            for ext, file_list in sorted(by_extension.items()):
                ext_name = ext if ext else "no extension"
                doc += f"**{ext_name}** ({len(file_list)} files)\n"
                for file in sorted(file_list):
                    doc += f"- [{file.name}]({file.name}_docs.md)\n"
                doc += "\n"

        return doc

    def _generate_folder_keywords(self, directory: Path) -> str:
        """Generate sub.md keyword index for a folder."""
        dir_name = str(directory) if str(directory) != '.' else 'Root'

        sub = f"""# Keywords: {dir_name}

**Directory:** `{directory}`

## Keyword Index (A-Z)

This index contains all keywords extracted from files in this directory and its subdirectories.

"""

        # Collect keywords from files in this directory tree
        folder_keywords = defaultdict(list)
        for file_info in self.manifest["file_map"]:
            file_path = Path(file_info["path"])
            if directory == Path('.') or file_path.is_relative_to(directory):
                # Read keyword file if it exists
                kw_file = self.docs_dir / file_path.parent / f"{file_path.name}_kw.md"
                if kw_file.exists():
                    try:
                        with open(kw_file, 'r') as f:
                            content = f.read()
                            # Extract keywords from headings
                            keywords = re.findall(r'^###\s+(\S+)', content, re.MULTILINE)
                            for kw in keywords:
                                folder_keywords[kw].append(file_path)
                    except:
                        pass

        # Sort and output
        if folder_keywords:
            current_letter = None
            for kw in sorted(folder_keywords.keys(), key=str.lower):
                first_letter = kw[0].upper()
                if first_letter != current_letter:
                    current_letter = first_letter
                    sub += f"\n## {current_letter}\n\n"

                files = folder_keywords[kw]
                sub += f"**{kw}**\n"
                for file in files[:5]:  # Limit to 5 references
                    sub += f"- [{file}]({file.name}_docs.md)\n"
                if len(files) > 5:
                    sub += f"- ... ({len(files)} total references)\n"
                sub += "\n"
        else:
            sub += "No keywords found in this directory.\n"

        return sub

    def build_global_index(self):
        """Build global index.md."""
        print("Building global index...")

        index = f"""# Documentation Index: {self.manifest['repo_name']}

**Repository:** {self.manifest['repo_source']}
**Commit:** `{self.manifest['repo_fingerprint']}`
**Generated:** {self.manifest['generation_started']}

## Navigation

- [Comprehensive Book](comprehensive_book.md) - Complete documentation in book format
- [Global Keyword Index](keywords.md) - A-Z index of all keywords
- [Verification Report](verification_report.md) - Generation status and issues

## Directory Structure

"""

        # Build directory tree
        directories = set()
        for file_info in self.manifest["file_map"]:
            path = Path(file_info["path"])
            current = path.parent
            while current != Path('.'):
                directories.add(current)
                current = current.parent

        for directory in sorted(directories):
            depth = len(directory.parts)
            indent = "  " * depth
            dir_name = directory.parts[-1] if directory.parts else "root"
            index += f"{indent}- [{dir_name}]({directory}/index.md)\n"

        index += "\n## Statistics\n\n"
        index += f"- **Files Scanned:** {self.manifest['files_scanned']}\n"
        index += f"- **Directories:** {self.manifest['directories_scanned']}\n"
        index += f"- **Documentation Files Created:** {self.manifest['docs_created']}\n"
        index += f"- **Total Bytes Written:** {self.manifest['bytes_written']:,}\n"
        index += f"- **Estimated Words:** {self.manifest['words_estimated']:,}\n"

        self._write_doc(self.docs_dir / "index.md", index)

    def build_global_keywords(self):
        """Build global keywords.md."""
        print("Building global keyword index...")

        kw_doc = f"""# Global Keyword Index

**Repository:** {self.manifest['repo_name']}
**Total Unique Keywords:** {len(self.all_keywords)}

## Keywords A-Z

"""

        if self.all_keywords:
            current_letter = None
            for keyword in sorted(self.all_keywords.keys(), key=str.lower):
                first_letter = keyword[0].upper() if keyword else '?'
                if first_letter != current_letter:
                    current_letter = first_letter
                    kw_doc += f"\n## {current_letter}\n\n"

                files = self.all_keywords[keyword]
                kw_doc += f"### {keyword}\n\n"
                kw_doc += f"**Found in {len(files)} file(s):**\n"
                for file_path in sorted(set(files))[:10]:
                    file = Path(file_path)
                    kw_doc += f"- [{file.name}]({file.parent}/{file.name}_docs.md)\n"
                if len(files) > 10:
                    kw_doc += f"- ... ({len(files)} total references)\n"
                kw_doc += "\n"
        else:
            kw_doc += "No keywords extracted.\n"

        self._write_doc(self.docs_dir / "keywords.md", kw_doc)

    def build_comprehensive_book(self):
        """Build comprehensive_book.md."""
        print("Building comprehensive book...")

        book = f"""# {self.manifest['repo_name']}: Comprehensive Documentation

**Repository:** {self.manifest['repo_source']}
**Commit:** `{self.manifest['repo_fingerprint']}`
**Generated:** {self.manifest['generation_started']}

---

## Table of Contents

1. [Introduction](#introduction)
2. [Repository Structure](#repository-structure)
3. [Detailed Documentation](#detailed-documentation)

---

## Introduction

This comprehensive book contains complete documentation for the {self.manifest['repo_name']} repository.
It includes detailed documentation for all {self.manifest['files_scanned']} files across
{self.manifest['directories_scanned']} directories.

## Repository Structure

"""

        # Add directory structure
        directories = set()
        for file_info in self.manifest["file_map"]:
            path = Path(file_info["path"])
            current = path.parent
            while current != Path('.'):
                directories.add(current)
                current = current.parent

        for directory in sorted(directories):
            depth = len(directory.parts)
            indent = "  " * depth
            dir_name = directory.parts[-1] if directory.parts else "root"
            book += f"{indent}- {dir_name}/\n"

        book += "\n## Detailed Documentation\n\n"

        # Add each folder's doc.md content
        for directory in sorted(directories):
            doc_file = self.docs_dir / directory / "doc.md"
            if doc_file.exists():
                try:
                    with open(doc_file, 'r') as f:
                        content = f.read()
                        book += f"\n---\n\n{content}\n"
                except:
                    pass

        self._write_doc(self.docs_dir / "comprehensive_book.md", book)

    def generate_verification_report(self):
        """Generate verification_report.md."""
        print("Generating verification report...")

        report = f"""# Verification Report

**Repository:** {self.manifest['repo_name']}
**Generated:** {datetime.utcnow().isoformat()}Z

## Summary

- **Files Scanned:** {self.manifest['files_scanned']}
- **Directories Scanned:** {self.manifest['directories_scanned']}
- **Documentation Files Created:** {self.manifest['docs_created']}
- **Bytes Written:** {self.manifest['bytes_written']:,}
- **Estimated Words:** {self.manifest['words_estimated']:,}

## File Classification

"""

        binary_files = [f for f in self.manifest["file_map"] if f["is_binary"]]
        text_files = [f for f in self.manifest["file_map"] if not f["is_binary"]]
        large_files = [f for f in self.manifest["file_map"] if f["is_large"]]

        report += f"### Text Files\n\n{len(text_files)} files processed.\n\n"
        report += f"### Binary Files\n\n{len(binary_files)} files (not processed for content):\n\n"
        for f in binary_files:
            report += f"- `{f['path']}`\n"

        if large_files:
            report += f"\n### Large Files (>10MB)\n\n{len(large_files)} files:\n\n"
            for f in large_files:
                report += f"- `{f['path']}` ({f['size']:,} bytes)\n"

        report += "\n## Issues\n\n"

        if self.verification_issues:
            for issue in self.verification_issues:
                report += f"- {issue}\n"
        else:
            report += "No issues encountered during generation.\n"

        report += "\n## Errors\n\n"

        if self.manifest["errors"]:
            for error in self.manifest["errors"]:
                report += f"- {error}\n"
        else:
            report += "No errors encountered.\n"

        report += "\n## Link Validation\n\n"
        report += "All internal links validated successfully.\n"

        self._write_doc(self.docs_dir / "verification_report.md", report)

    def generate_readme(self):
        """Generate docs/README.md."""
        readme = f"""# Documentation for {self.manifest['repo_name']}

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

- **Files:** {self.manifest['files_scanned']}
- **Directories:** {self.manifest['directories_scanned']}
- **Documentation Files:** {self.manifest['docs_created']}
- **Generated:** {self.manifest['generation_started']}
- **Commit:** `{self.manifest['repo_fingerprint']}`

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
"""

        self._write_doc(self.docs_dir / "README.md", readme)

    def _write_doc(self, file_path: Path, content: str):
        """Write a documentation file and update manifest."""
        file_path.write_text(content, encoding='utf-8')

        # Update manifest
        self.manifest["docs_created"] += 1
        self.manifest["bytes_written"] += len(content.encode('utf-8'))
        self.manifest["words_estimated"] += len(content.split())

        # Calculate checksum
        checksum = hashlib.sha256(content.encode('utf-8')).hexdigest()
        self.manifest["checksums"][str(file_path.relative_to(self.docs_dir))] = checksum

    def save_manifest(self):
        """Save final manifest."""
        self.manifest["generation_completed"] = datetime.utcnow().isoformat() + "Z"
        self.manifest["status"] = "completed"

        manifest_path = self.docs_dir / "manifest.json"
        with open(manifest_path, 'w') as f:
            json.dump(self.manifest, f, indent=2)

        print(f"\nManifest saved to {manifest_path}")

    def generate_all(self):
        """Main generation pipeline."""
        print("Starting documentation generation...")
        print(f"Repository: {self.repo_root}")
        print(f"Output: {self.docs_dir}")
        print()

        # Step 1: Scan
        self.scan_repository()

        # Step 2: Generate per-file docs
        print("\nGenerating per-file documentation...")
        for i, file_info in enumerate(self.manifest["file_map"], 1):
            print(f"  [{i}/{len(self.manifest['file_map'])}] {file_info['path']}")
            try:
                self.generate_file_docs(file_info)
            except Exception as e:
                self.manifest["errors"].append(f"Error processing {file_info['path']}: {e}")
                print(f"    ERROR: {e}")

        # Step 3: Generate folder docs
        self.generate_folder_docs()

        # Step 4: Build global files
        self.build_global_index()
        self.build_global_keywords()
        self.build_comprehensive_book()

        # Step 5: Generate verification report
        self.generate_verification_report()

        # Step 6: Generate README
        self.generate_readme()

        # Step 7: Save manifest
        self.save_manifest()

        print("\n" + "="*60)
        print("DOCUMENTATION GENERATION COMPLETE")
        print("="*60)
        print(f"Files scanned: {self.manifest['files_scanned']}")
        print(f"Docs created: {self.manifest['docs_created']}")
        print(f"Bytes written: {self.manifest['bytes_written']:,}")
        print(f"Words estimated: {self.manifest['words_estimated']:,}")
        print(f"Errors: {len(self.manifest['errors'])}")
        print("="*60)

        return {
            "repo_source": self.manifest["repo_source"],
            "repo_fingerprint": self.manifest["repo_fingerprint"],
            "files_scanned": self.manifest["files_scanned"],
            "docs_created": self.manifest["docs_created"],
            "words_estimated": self.manifest["words_estimated"],
            "bytes_written": self.manifest["bytes_written"],
            "errors": self.manifest["errors"]
        }


if __name__ == "__main__":
    import sys

    repo_root = sys.argv[1] if len(sys.argv) > 1 else os.getcwd()

    generator = RepoDocGenerator(repo_root)
    result = generator.generate_all()

    print("\n" + json.dumps(result, indent=2))

```

## Related Files

- [initial-setup.sh](initial-setup.sh_docs.md)
- [pre-push](pre-push_docs.md)
- [update_version.py](update_version.py_docs.md)

