# Documentation: repo_book_generator.py
**File Type**: text
**Last Modified**: 2025-11-15T13:51:51.821916
**Size**: 33229 bytes

## Metadata

- **Path**: `repo_book_generator.py`
- **Extension**: `.py`
- **Lines**: 791
- **Characters**: 33229

## Original Source

```py
#!/usr/bin/env python3
"""
World's Best Repo Book Generator and Index Builder
Generates comprehensive documentation for a repository.
"""

import os
import json
import hashlib
import re
from pathlib import Path
from datetime import datetime
from collections import defaultdict
from typing import Dict, List, Set, Tuple
import sys

class RepoBookGenerator:
    def __init__(self, repo_root: str, output_dir: str = "docs"):
        self.repo_root = Path(repo_root)
        self.output_dir = self.repo_root / output_dir
        self.manifest = {
            "repo_source": str(self.repo_root),
            "repo_fingerprint": "",
            "generator_version": "1.0.0",
            "file_count": 0,
            "docs_count": 0,
            "bytes_written": 0,
            "start_time": datetime.now().isoformat(),
            "end_time": "",
            "files": {},
            "checksums": {}
        }
        self.global_keywords = defaultdict(list)
        self.progress_log = []
        self.verification_issues = []
        self.errors = []

    def compute_repo_fingerprint(self, commit_sha: str = None) -> str:
        """Compute unique fingerprint for the repository"""
        if commit_sha:
            return commit_sha

        # Use file list + mtimes as fingerprint
        file_list = sorted(str(f) for f in self.repo_root.rglob('*') if f.is_file())
        fingerprint_data = ''.join(file_list).encode('utf-8')
        return hashlib.sha256(fingerprint_data).hexdigest()

    def classify_file(self, filepath: Path) -> str:
        """Classify file as text, binary, or large"""
        binary_extensions = {'.png', '.jpg', '.jpeg', '.gif', '.ico', '.svg',
                            '.zip', '.tar', '.gz', '.parquet', '.lance', '.txn', '.manifest'}

        if filepath.suffix.lower() in binary_extensions or 'lancedb' in str(filepath):
            return 'binary'

        try:
            size = filepath.stat().st_size
            if size > 100 * 1024 * 1024:  # 100MB
                return 'large'

            # Try to read as text
            with open(filepath, 'r', encoding='utf-8', errors='strict') as f:
                f.read(512)
            return 'text'
        except:
            try:
                with open(filepath, 'rb') as f:
                    chunk = f.read(512)
                    if b'\x00' in chunk:
                        return 'binary'
            except:
                pass
            return 'text'

    def extract_keywords(self, content: str, filepath: Path) -> List[Dict[str, str]]:
        """Extract keywords from file content"""
        keywords = []
        seen = set()

        # Extract Python identifiers (class, function, variable names)
        if filepath.suffix == '.py':
            # Classes
            for match in re.finditer(r'class\s+([A-Z][a-zA-Z0-9_]*)', content):
                kw = match.group(1)
                if kw not in seen:
                    keywords.append({
                        'keyword': kw,
                        'type': 'class',
                        'description': f'Class defined in {filepath.name}'
                    })
                    seen.add(kw)

            # Functions
            for match in re.finditer(r'def\s+([a-zA-Z_][a-zA-Z0-9_]*)', content):
                kw = match.group(1)
                if kw not in seen and not kw.startswith('_'):
                    keywords.append({
                        'keyword': kw,
                        'type': 'function',
                        'description': f'Function defined in {filepath.name}'
                    })
                    seen.add(kw)

            # Imports
            for match in re.finditer(r'(?:from|import)\s+([a-zA-Z_][a-zA-Z0-9_.]*)', content):
                kw = match.group(1)
                if kw not in seen:
                    keywords.append({
                        'keyword': kw,
                        'type': 'import',
                        'description': f'Imported in {filepath.name}'
                    })
                    seen.add(kw)

        # Extract markdown headers
        elif filepath.suffix == '.md':
            for match in re.finditer(r'^#{1,6}\s+(.+)$', content, re.MULTILINE):
                kw = match.group(1).strip()
                if kw and kw not in seen:
                    keywords.append({
                        'keyword': kw,
                        'type': 'heading',
                        'description': f'Section in {filepath.name}'
                    })
                    seen.add(kw)

        # Extract YAML/JSON keys
        elif filepath.suffix in ['.yaml', '.yml', '.json']:
            for match in re.finditer(r'["\']?([a-zA-Z_][a-zA-Z0-9_]*)["\']?\s*:', content):
                kw = match.group(1)
                if kw not in seen:
                    keywords.append({
                        'keyword': kw,
                        'type': 'config_key',
                        'description': f'Configuration key in {filepath.name}'
                    })
                    seen.add(kw)

        return keywords

    def generate_file_docs(self, filepath: Path, rel_path: Path, file_type: str) -> Tuple[str, int]:
        """Generate documentation for a single file"""
        docs_content = []
        word_count = 0

        # Header
        docs_content.append(f"# Documentation: {rel_path}\n")
        docs_content.append(f"**File Type**: {file_type}\n")
        docs_content.append(f"**Last Modified**: {datetime.fromtimestamp(filepath.stat().st_mtime).isoformat()}\n")
        docs_content.append(f"**Size**: {filepath.stat().st_size} bytes\n\n")

        if file_type == 'binary':
            docs_content.append("## Binary File\n\n")
            docs_content.append(f"This is a binary file that cannot be displayed as text.\n")
            docs_content.append(f"File extension: `{filepath.suffix}`\n\n")
            docs_content.append("### Handling Instructions\n\n")
            docs_content.append("This file should be handled as binary data.\n")

        elif file_type == 'large':
            docs_content.append("## Large File\n\n")
            docs_content.append(f"This file exceeds 100MB and is not fully processed.\n")
            docs_content.append(f"File size: {filepath.stat().st_size / (1024*1024):.2f} MB\n\n")

        else:  # text file
            try:
                with open(filepath, 'r', encoding='utf-8', errors='replace') as f:
                    content = f.read()

                # Metadata
                docs_content.append("## Metadata\n\n")
                docs_content.append(f"- **Path**: `{rel_path}`\n")
                docs_content.append(f"- **Extension**: `{filepath.suffix}`\n")
                docs_content.append(f"- **Lines**: {len(content.splitlines())}\n")
                docs_content.append(f"- **Characters**: {len(content)}\n\n")

                # Original source
                docs_content.append("## Original Source\n\n")
                docs_content.append(f"```{filepath.suffix[1:] if filepath.suffix else 'text'}\n")
                if len(content) > 500000:  # Truncate very large files
                    docs_content.append(content[:500000])
                    docs_content.append("\n... (content truncated) ...\n")
                else:
                    docs_content.append(content)
                docs_content.append("\n```\n\n")

                # High-level overview
                docs_content.append("## Overview\n\n")
                if filepath.suffix == '.py':
                    docs_content.append(self._analyze_python_file(content, filepath))
                elif filepath.suffix == '.md':
                    docs_content.append(self._analyze_markdown_file(content))
                elif filepath.suffix in ['.yaml', '.yml']:
                    docs_content.append(self._analyze_yaml_file(content))
                elif filepath.suffix == '.json':
                    docs_content.append(self._analyze_json_file(content))
                else:
                    docs_content.append(f"This is a {filepath.suffix or 'text'} file.\n\n")

                # Performance & security notes
                docs_content.append("## Notes\n\n")
                docs_content.append("### Performance\n\n")
                docs_content.append("*Analysis pending*\n\n")
                docs_content.append("### Security\n\n")

                # Check for potential secrets
                if re.search(r'(password|secret|api[_-]?key|token|credential)', content, re.IGNORECASE):
                    docs_content.append("**WARNING**: This file may contain sensitive information. Review carefully.\n\n")
                    self.verification_issues.append(f"Potential secrets in {rel_path}")
                else:
                    docs_content.append("No obvious security concerns detected.\n\n")

            except Exception as e:
                docs_content.append(f"## Error\n\nCould not read file: {str(e)}\n\n")
                self.errors.append(f"Error reading {rel_path}: {str(e)}")

        result = ''.join(docs_content)
        word_count = len(result.split())
        return result, word_count

    def _analyze_python_file(self, content: str, filepath: Path) -> str:
        """Analyze Python file structure"""
        analysis = []

        # Docstring
        docstring_match = re.search(r'^[\'"]{3}(.+?)[\'"]{3}', content, re.DOTALL | re.MULTILINE)
        if docstring_match:
            analysis.append(f"**Module Description**: {docstring_match.group(1).strip()}\n\n")

        # Classes
        classes = re.findall(r'class\s+([A-Z][a-zA-Z0-9_]*)', content)
        if classes:
            analysis.append(f"**Classes**: {', '.join(set(classes))}\n\n")

        # Functions
        functions = re.findall(r'def\s+([a-zA-Z_][a-zA-Z0-9_]*)', content)
        public_functions = [f for f in functions if not f.startswith('_')]
        if public_functions:
            analysis.append(f"**Public Functions**: {', '.join(set(public_functions))}\n\n")

        # Imports
        imports = re.findall(r'(?:from|import)\s+([a-zA-Z_][a-zA-Z0-9_.]*)', content)
        if imports:
            analysis.append(f"**Key Imports**: {', '.join(list(set(imports))[:10])}\n\n")

        if not analysis:
            analysis.append("Python source file.\n\n")

        return ''.join(analysis)

    def _analyze_markdown_file(self, content: str) -> str:
        """Analyze Markdown file structure"""
        analysis = []

        # Extract headers
        headers = re.findall(r'^(#{1,6})\s+(.+)$', content, re.MULTILINE)
        if headers:
            analysis.append("**Document Structure**:\n\n")
            for level, title in headers[:20]:  # First 20 headers
                analysis.append(f"{'  ' * (len(level) - 1)}- {title}\n")
            analysis.append("\n")
        else:
            analysis.append("Markdown document.\n\n")

        return ''.join(analysis)

    def _analyze_yaml_file(self, content: str) -> str:
        """Analyze YAML file structure"""
        return "YAML configuration file.\n\n"

    def _analyze_json_file(self, content: str) -> str:
        """Analyze JSON file structure"""
        return "JSON data file.\n\n"

    def generate_file_keywords(self, filepath: Path, rel_path: Path, content: str = None) -> Tuple[str, List[Dict]]:
        """Generate keyword index for a file"""
        if content is None:
            try:
                with open(filepath, 'r', encoding='utf-8', errors='replace') as f:
                    content = f.read()
            except:
                content = ""

        keywords = self.extract_keywords(content, filepath)

        kw_content = []
        kw_content.append(f"# Keywords: {rel_path}\n\n")

        if keywords:
            kw_content.append("## Extracted Keywords\n\n")

            # Group by type
            by_type = defaultdict(list)
            for kw in keywords:
                by_type[kw['type']].append(kw)

            for kw_type, items in sorted(by_type.items()):
                kw_content.append(f"### {kw_type.replace('_', ' ').title()}\n\n")
                for item in sorted(items, key=lambda x: x['keyword']):
                    kw_content.append(f"- **{item['keyword']}**: {item['description']}\n")
                kw_content.append("\n")
        else:
            kw_content.append("No keywords extracted.\n\n")

        return ''.join(kw_content), keywords

    def process_file(self, filepath: Path) -> Dict:
        """Process a single file: generate docs and keywords"""
        try:
            rel_path = filepath.relative_to(self.repo_root)
            file_type = self.classify_file(filepath)

            # Create output directory
            out_dir = self.output_dir / rel_path.parent
            out_dir.mkdir(parents=True, exist_ok=True)

            # Generate documentation
            docs_content, word_count = self.generate_file_docs(filepath, rel_path, file_type)
            docs_file = out_dir / f"{filepath.name}_docs.md"

            with open(docs_file, 'w', encoding='utf-8') as f:
                f.write(docs_content)

            bytes_written = len(docs_content.encode('utf-8'))

            # Generate keywords
            kw_content = ""
            keywords = []
            if file_type == 'text':
                try:
                    with open(filepath, 'r', encoding='utf-8', errors='replace') as f:
                        content = f.read()
                    kw_content, keywords = self.generate_file_keywords(filepath, rel_path, content)
                    kw_file = out_dir / f"{filepath.name}_kw.md"
                    with open(kw_file, 'w', encoding='utf-8') as f:
                        f.write(kw_content)
                    bytes_written += len(kw_content.encode('utf-8'))

                    # Add to global keywords
                    for kw in keywords:
                        self.global_keywords[kw['keyword']].append({
                            'file': str(rel_path),
                            'type': kw['type'],
                            'description': kw['description']
                        })
                except:
                    pass

            # Update manifest
            self.manifest['files'][str(rel_path)] = {
                'type': file_type,
                'size': filepath.stat().st_size,
                'docs_file': str(docs_file.relative_to(self.output_dir)),
                'word_count': word_count
            }

            self.progress_log.append({
                'file': str(rel_path),
                'bytes_processed': filepath.stat().st_size,
                'docs_created': 2 if kw_content else 1,
                'error': None
            })

            return {
                'success': True,
                'file': str(rel_path),
                'bytes_written': bytes_written,
                'docs_count': 2 if kw_content else 1
            }

        except Exception as e:
            self.errors.append(f"Error processing {filepath}: {str(e)}")
            self.progress_log.append({
                'file': str(filepath),
                'bytes_processed': 0,
                'docs_created': 0,
                'error': str(e)
            })
            return {
                'success': False,
                'file': str(filepath),
                'error': str(e)
            }

    def generate_folder_docs(self, folder_path: Path):
        """Generate index.md, doc.md, and sub.md for a folder"""
        try:
            rel_folder = folder_path.relative_to(self.repo_root) if folder_path != self.repo_root else Path('.')
            out_dir = self.output_dir / rel_folder
            out_dir.mkdir(parents=True, exist_ok=True)

            # Get children
            children_files = []
            children_dirs = []

            try:
                for item in folder_path.iterdir():
                    if item.name.startswith('.'):
                        continue
                    if item.is_file():
                        children_files.append(item)
                    elif item.is_dir():
                        children_dirs.append(item)
            except:
                pass

            # Generate index.md
            index_content = []
            index_content.append(f"# Index: {rel_folder if str(rel_folder) != '.' else 'Repository Root'}\n\n")

            if children_dirs:
                index_content.append("## Subdirectories\n\n")
                for d in sorted(children_dirs):
                    index_content.append(f"- [{d.name}/]({d.name}/index.md)\n")
                index_content.append("\n")

            if children_files:
                index_content.append("## Files\n\n")
                for f in sorted(children_files):
                    rel_file = f.relative_to(self.repo_root)
                    if str(rel_file) in self.manifest['files']:
                        docs_link = f"{f.name}_docs.md"
                        index_content.append(f"- [{f.name}]({docs_link})\n")
                index_content.append("\n")

            with open(out_dir / "index.md", 'w', encoding='utf-8') as f:
                f.write(''.join(index_content))

            # Generate doc.md
            doc_content = []
            doc_content.append(f"# Documentation: {rel_folder if str(rel_folder) != '.' else 'Repository Root'}\n\n")
            doc_content.append("## Purpose\n\n")

            # Infer purpose from folder name and contents
            folder_name = folder_path.name if folder_path != self.repo_root else "root"
            if folder_name in ['tests', 'test']:
                doc_content.append("This directory contains test files.\n\n")
            elif folder_name in ['docs', 'documentation']:
                doc_content.append("This directory contains documentation.\n\n")
            elif folder_name in ['scripts', 'bin']:
                doc_content.append("This directory contains executable scripts.\n\n")
            elif folder_name in ['config', 'configs']:
                doc_content.append("This directory contains configuration files.\n\n")
            else:
                doc_content.append(f"This directory is part of the `{folder_name}` module.\n\n")

            doc_content.append(f"**Total Files**: {len(children_files)}\n")
            doc_content.append(f"**Total Subdirectories**: {len(children_dirs)}\n\n")

            with open(out_dir / "doc.md", 'w', encoding='utf-8') as f:
                f.write(''.join(doc_content))

            # Generate sub.md (merged keywords from descendants)
            sub_content = []
            sub_content.append(f"# Keywords Index: {rel_folder if str(rel_folder) != '.' else 'Repository Root'}\n\n")
            sub_content.append("This index contains keywords from all files in this directory and subdirectories.\n\n")

            # Collect keywords from this folder's files
            folder_keywords = defaultdict(list)
            for f in children_files:
                rel_file = f.relative_to(self.repo_root)
                if str(rel_file) in self.manifest['files']:
                    kw_file = out_dir / f"{f.name}_kw.md"
                    if kw_file.exists():
                        for keyword, locations in self.global_keywords.items():
                            for loc in locations:
                                if loc['file'] == str(rel_file):
                                    folder_keywords[keyword].append(loc)

            if folder_keywords:
                # Sort keywords alphabetically
                for keyword in sorted(folder_keywords.keys()):
                    sub_content.append(f"### {keyword}\n\n")
                    for loc in folder_keywords[keyword]:
                        sub_content.append(f"- {loc['description']} ([{loc['file']}]({loc['file']}_docs.md))\n")
                    sub_content.append("\n")
            else:
                sub_content.append("No keywords found in this directory.\n\n")

            with open(out_dir / "sub.md", 'w', encoding='utf-8') as f:
                f.write(''.join(sub_content))

        except Exception as e:
            self.errors.append(f"Error generating folder docs for {folder_path}: {str(e)}")

    def generate_global_keywords(self):
        """Generate global keywords.md"""
        content = []
        content.append("# Global Keyword Index\n\n")
        content.append("This is a comprehensive A-Z index of all keywords extracted from the repository.\n\n")

        if not self.global_keywords:
            content.append("No keywords extracted.\n\n")
        else:
            # Group by first letter
            by_letter = defaultdict(list)
            for keyword in sorted(self.global_keywords.keys(), key=str.lower):
                first_letter = keyword[0].upper() if keyword else '?'
                by_letter[first_letter].append(keyword)

            # Generate index
            for letter in sorted(by_letter.keys()):
                content.append(f"## {letter}\n\n")
                for keyword in by_letter[letter]:
                    content.append(f"### {keyword}\n\n")
                    locations = self.global_keywords[keyword]
                    for loc in locations[:10]:  # Limit to first 10 occurrences
                        content.append(f"- {loc['description']} - `{loc['file']}`\n")
                    if len(locations) > 10:
                        content.append(f"- *(and {len(locations) - 10} more occurrences)*\n")
                    content.append("\n")

        with open(self.output_dir / "keywords.md", 'w', encoding='utf-8') as f:
            f.write(''.join(content))

        return len(''.join(content).encode('utf-8'))

    def generate_global_index(self):
        """Generate global index.md"""
        content = []
        content.append("# Repository Documentation Index\n\n")
        content.append(f"**Generated**: {datetime.now().isoformat()}\n\n")
        content.append(f"**Repository**: {self.manifest['repo_source']}\n\n")
        content.append(f"**Commit**: {self.manifest['repo_fingerprint']}\n\n")

        content.append("## Quick Links\n\n")
        content.append("- [Keywords Index](keywords.md)\n")
        content.append("- [Comprehensive Book](comprehensive_book.md)\n")
        content.append("- [Verification Report](verification_report.md)\n\n")

        content.append("## Directory Structure\n\n")
        content.append("- [Root Directory](./index.md)\n\n")

        # List all directories
        all_dirs = set()
        for file_path in self.manifest['files'].keys():
            parts = Path(file_path).parts
            for i in range(len(parts)):
                all_dirs.add('/'.join(parts[:i+1]))

        for dir_path in sorted(all_dirs):
            if '/' in dir_path:
                content.append(f"- [{dir_path}/]({dir_path}/index.md)\n")

        content.append("\n")

        with open(self.output_dir / "index.md", 'w', encoding='utf-8') as f:
            f.write(''.join(content))

        return len(''.join(content).encode('utf-8'))

    def generate_comprehensive_book(self):
        """Generate comprehensive_book.md"""
        content = []
        content.append("# Comprehensive Repository Book\n\n")
        content.append(f"**Repository**: {self.manifest['repo_source']}\n\n")
        content.append(f"**Generated**: {datetime.now().isoformat()}\n\n")
        content.append(f"**Commit**: {self.manifest['repo_fingerprint']}\n\n")

        content.append("---\n\n")
        content.append("# Table of Contents\n\n")
        content.append("This book is organized by directory structure, with each directory forming a chapter.\n\n")

        # Introduction from root doc.md
        content.append("# Introduction\n\n")
        root_doc = self.output_dir / "doc.md"
        if root_doc.exists():
            with open(root_doc, 'r', encoding='utf-8') as f:
                content.append(f.read())
                content.append("\n\n")

        # Collect all folders
        all_folders = set()
        for file_path in self.manifest['files'].keys():
            folder = str(Path(file_path).parent)
            if folder != '.':
                all_folders.add(folder)

        # Generate chapters for each folder
        for folder in sorted(all_folders):
            content.append(f"# Chapter: {folder}\n\n")

            folder_doc = self.output_dir / folder / "doc.md"
            if folder_doc.exists():
                with open(folder_doc, 'r', encoding='utf-8') as f:
                    content.append(f.read())
                    content.append("\n\n")

            # List files in folder
            folder_files = [f for f in self.manifest['files'].keys() if str(Path(f).parent) == folder]
            if folder_files:
                content.append(f"## Files in {folder}\n\n")
                for file_path in sorted(folder_files):
                    file_info = self.manifest['files'][file_path]
                    content.append(f"- **{Path(file_path).name}** ({file_info['type']}, {file_info['size']} bytes)\n")
                content.append("\n")

        content.append("\n---\n\n")
        content.append(f"*End of Comprehensive Book - Generated {datetime.now().isoformat()}*\n")

        book_content = ''.join(content)
        with open(self.output_dir / "comprehensive_book.md", 'w', encoding='utf-8') as f:
            f.write(book_content)

        return len(book_content.encode('utf-8'))

    def generate_verification_report(self):
        """Generate verification_report.md"""
        content = []
        content.append("# Verification Report\n\n")
        content.append(f"**Generated**: {datetime.now().isoformat()}\n\n")

        content.append("## Summary\n\n")
        content.append(f"- **Files Scanned**: {self.manifest['file_count']}\n")
        content.append(f"- **Docs Created**: {self.manifest['docs_count']}\n")
        content.append(f"- **Errors**: {len(self.errors)}\n")
        content.append(f"- **Warnings**: {len(self.verification_issues)}\n\n")

        if self.errors:
            content.append("## Errors\n\n")
            for error in self.errors:
                content.append(f"- {error}\n")
            content.append("\n")

        if self.verification_issues:
            content.append("## Warnings\n\n")
            for issue in self.verification_issues:
                content.append(f"- {issue}\n")
            content.append("\n")

        content.append("## File Type Distribution\n\n")
        type_counts = defaultdict(int)
        for file_info in self.manifest['files'].values():
            type_counts[file_info['type']] += 1

        for file_type, count in sorted(type_counts.items()):
            content.append(f"- **{file_type}**: {count} files\n")
        content.append("\n")

        with open(self.output_dir / "verification_report.md", 'w', encoding='utf-8') as f:
            f.write(''.join(content))

        return len(''.join(content).encode('utf-8'))

    def save_manifest(self):
        """Save manifest.json"""
        self.manifest['end_time'] = datetime.now().isoformat()

        with open(self.output_dir / "manifest.json", 'w', encoding='utf-8') as f:
            json.dump(self.manifest, f, indent=2)

    def generate_readme(self):
        """Generate README.md for docs"""
        content = []
        content.append("# Repository Documentation\n\n")
        content.append("This directory contains automatically generated documentation for the entire repository.\n\n")

        content.append("## Structure\n\n")
        content.append("- **manifest.json**: Metadata about the documentation generation process\n")
        content.append("- **index.md**: Root index linking to all folders\n")
        content.append("- **keywords.md**: Global A-Z keyword index\n")
        content.append("- **comprehensive_book.md**: Complete book-style documentation\n")
        content.append("- **verification_report.md**: Verification and error report\n\n")

        content.append("## File Documentation\n\n")
        content.append("Each file in the repository has two generated documents:\n\n")
        content.append("- `<filename>_docs.md`: Full documentation including source code\n")
        content.append("- `<filename>_kw.md`: Extracted keywords and their descriptions\n\n")

        content.append("## Folder Documentation\n\n")
        content.append("Each folder has three generated documents:\n\n")
        content.append("- `index.md`: Directory listing with links\n")
        content.append("- `doc.md`: Narrative context about the folder\n")
        content.append("- `sub.md`: Merged keyword index for the folder\n\n")

        content.append("## Generation Info\n\n")
        content.append(f"- **Generated**: {self.manifest['start_time']}\n")
        content.append(f"- **Generator Version**: {self.manifest['generator_version']}\n")
        content.append(f"- **Files Processed**: {self.manifest['file_count']}\n")
        content.append(f"- **Docs Created**: {self.manifest['docs_count']}\n\n")

        with open(self.output_dir / "README.md", 'w', encoding='utf-8') as f:
            f.write(''.join(content))

    def run(self, commit_sha: str = None):
        """Execute the complete documentation generation process"""
        print("=" * 80)
        print("REPO BOOK GENERATOR - Starting")
        print("=" * 80)

        # Phase 1: Bootstrap
        print("\n[1/7] Bootstrap...")
        self.manifest['repo_fingerprint'] = self.compute_repo_fingerprint(commit_sha)
        self.output_dir.mkdir(parents=True, exist_ok=True)

        # Phase 2: Scan
        print("[2/7] Scanning repository...")
        all_files = list(self.repo_root.rglob('*'))
        files_to_process = [f for f in all_files if f.is_file() and not f.name.startswith('.')]
        self.manifest['file_count'] = len(files_to_process)
        print(f"      Found {len(files_to_process)} files")

        # Phase 3: Process files
        print("[3/7] Processing files...")
        docs_count = 0
        bytes_written = 0

        for i, filepath in enumerate(files_to_process):
            if i % 50 == 0:
                print(f"      Progress: {i}/{len(files_to_process)} files...")

            result = self.process_file(filepath)
            if result['success']:
                docs_count += result.get('docs_count', 0)
                bytes_written += result.get('bytes_written', 0)

        self.manifest['docs_count'] = docs_count
        self.manifest['bytes_written'] = bytes_written
        print(f"      Created {docs_count} documentation files")

        # Phase 4: Process folders
        print("[4/7] Processing folders...")
        all_folders = set()
        for f in files_to_process:
            parent = f.parent
            while parent >= self.repo_root:
                all_folders.add(parent)
                if parent == self.repo_root:
                    break
                parent = parent.parent

        for folder in sorted(all_folders):
            self.generate_folder_docs(folder)

        print(f"      Processed {len(all_folders)} folders")

        # Phase 5: Generate global documents
        print("[5/7] Generating global documents...")
        bytes_written += self.generate_global_keywords()
        bytes_written += self.generate_global_index()
        bytes_written += self.generate_comprehensive_book()
        self.manifest['bytes_written'] = bytes_written

        # Phase 6: Verification
        print("[6/7] Generating verification report...")
        self.generate_verification_report()

        # Phase 7: Finalize
        print("[7/7] Finalizing...")
        self.generate_readme()
        self.save_manifest()

        # Save progress log
        with open(self.output_dir / ".progress.log", 'w', encoding='utf-8') as f:
            json.dump(self.progress_log, f, indent=2)

        print("\n" + "=" * 80)
        print("GENERATION COMPLETE")
        print("=" * 80)
        print(f"Files scanned: {self.manifest['file_count']}")
        print(f"Docs created: {self.manifest['docs_count']}")
        print(f"Bytes written: {self.manifest['bytes_written']:,}")
        print(f"Errors: {len(self.errors)}")
        print(f"Warnings: {len(self.verification_issues)}")
        print(f"\nOutput directory: {self.output_dir}")
        print("=" * 80)

        # Return summary
        return {
            "repo_source": str(self.repo_root),
            "repo_fingerprint": self.manifest['repo_fingerprint'],
            "files_scanned": self.manifest['file_count'],
            "docs_created": self.manifest['docs_count'],
            "words_estimated": self.manifest['bytes_written'] // 6,  # Rough estimate
            "bytes_written": self.manifest['bytes_written'],
            "errors": self.errors
        }


if __name__ == "__main__":
    # Get commit SHA from command line or use None
    commit_sha = sys.argv[1] if len(sys.argv) > 1 else None

    # Run generator
    generator = RepoBookGenerator("/home/user/graphrag", "docs")
    summary = generator.run(commit_sha=commit_sha)

    # Print JSON summary
    print("\n" + "=" * 80)
    print("JSON SUMMARY")
    print("=" * 80)
    print(json.dumps(summary, indent=2))

```

## Overview

**Module Description**: World's Best Repo Book Generator and Index Builder
Generates comprehensive documentation for a repository.

**Classes**: RepoBookGenerator

**Public Functions**: run, generate_global_keywords, generate_comprehensive_book, generate_folder_docs, process_file, compute_repo_fingerprint, save_manifest, generate_file_keywords, generate_file_docs, extract_keywords, classify_file, generate_global_index, generate_verification_report, generate_readme

**Key Imports**: sys, defaultdict, json, hashlib, Path, folder, typing, re, collections, pathlib

## Notes

### Performance

*Analysis pending*

### Security

**WARNING**: This file may contain sensitive information. Review carefully.

