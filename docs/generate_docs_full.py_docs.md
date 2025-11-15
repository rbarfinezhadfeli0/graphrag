# File Documentation: generate_docs_full.py

## File Metadata
- **Path**: `generate_docs_full.py`
- **Type**: Python
- **Size**: 23,004 characters (1,937 words, 657 lines)
- **Extension**: `.py`

## Original Source

```py
#!/usr/bin/env python3
"""
Complete Repository Book Generator
Generates comprehensive documentation for entire repository with _docs.md and _kw.md for each file
"""

import os
import json
import hashlib
import mimetypes
import subprocess
import re
from pathlib import Path
from datetime import datetime
from collections import defaultdict
import textwrap

class RepoBookGenerator:
    def __init__(self, repo_path, docs_path="docs", batch_size=50):
        self.repo_path = Path(repo_path)
        self.docs_path = self.repo_path / docs_path
        self.internal_path = self.docs_path / ".internal"
        self.progress_log_path = self.internal_path / "progress.log"
        self.batch_size = batch_size

        # Stats
        self.stats = {
            "files_scanned": 0,
            "files_readable": 0,
            "files_binary": 0,
            "files_skipped": 0,
            "docs_created": 0,
            "keywords_extracted": 0,
            "words_generated": 0,
            "bytes_written": 0,
            "errors": []
        }

        # Binary file extensions
        self.binary_extensions = {
            '.png', '.jpg', '.jpeg', '.gif', '.ico', '.svg', '.bmp',
            '.pdf', '.zip', '.tar', '.gz', '.bz2', '.xz', '.7z',
            '.exe', '.dll', '.so', '.dylib', '.pyc', '.pyo',
            '.woff', '.woff2', '.ttf', '.eot', '.otf', '.parquet'
        }

        # Initialize
        self.internal_path.mkdir(parents=True, exist_ok=True)

        # Global keyword index
        self.global_keywords = defaultdict(list)

    def get_git_info(self):
        """Get git repository information"""
        try:
            commit_sha = subprocess.check_output(
                ['git', 'rev-parse', 'HEAD'],
                cwd=self.repo_path
            ).decode('utf-8').strip()

            try:
                repo_url = subprocess.check_output(
                    ['git', 'remote', 'get-url', 'origin'],
                    cwd=self.repo_path
                ).decode('utf-8').strip()
            except:
                repo_url = "local-repository"

            return {
                "commit_sha": commit_sha,
                "repo_url": repo_url
            }
        except:
            return {
                "commit_sha": "unknown",
                "repo_url": "unknown"
            }

    def scan_files(self):
        """Scan all files in repository"""
        print("Scanning repository files...")
        files = []
        folders = set()

        for root, dirs, filenames in os.walk(self.repo_path):
            # Skip .git and docs directories
            dirs[:] = [d for d in dirs if d not in ['.git', 'docs', '__pycache__', '.pytest_cache', 'node_modules']]

            rel_root = Path(root).relative_to(self.repo_path)
            if str(rel_root) != '.':
                folders.add(str(rel_root))

            for filename in filenames:
                filepath = Path(root) / filename
                rel_path = filepath.relative_to(self.repo_path)

                try:
                    file_stat = filepath.stat()
                    file_info = {
                        "path": str(rel_path),
                        "abs_path": str(filepath),
                        "size": file_stat.st_size,
                        "mtime": file_stat.st_mtime,
                        "is_binary": self.is_binary_file(filepath),
                        "folder": str(rel_root) if str(rel_root) != '.' else 'root'
                    }
                    files.append(file_info)
                    self.stats["files_scanned"] += 1
                except Exception as e:
                    self.stats["errors"].append(f"Error scanning {rel_path}: {str(e)}")

        # Save file list
        with open(self.internal_path / "file_list.json", "w") as f:
            json.dump(files, f, indent=2)

        with open(self.internal_path / "folders.json", "w") as f:
            json.dump(sorted(list(folders)), f, indent=2)

        print(f"Scanned {len(files)} files in {len(folders)} folders")
        return files, sorted(list(folders))

    def is_binary_file(self, filepath):
        """Check if file is binary"""
        if filepath.suffix.lower() in self.binary_extensions:
            return True

        mime_type, _ = mimetypes.guess_type(str(filepath))
        if mime_type and not mime_type.startswith('text'):
            return True

        try:
            with open(filepath, 'rb') as f:
                chunk = f.read(8192)
                if b'\x00' in chunk:
                    return True
        except:
            pass

        return False

    def log_progress(self, message):
        """Log progress to file"""
        timestamp = datetime.now().isoformat()
        with open(self.progress_log_path, 'a') as f:
            f.write(f"[{timestamp}] {message}\n")
        print(message)

    def extract_keywords(self, content, filepath):
        """Extract keywords from file content"""
        keywords = []

        # Extract Python class names
        for match in re.finditer(r'class\s+(\w+)', content):
            keywords.append(("class", match.group(1)))

        # Extract Python function/method names
        for match in re.finditer(r'def\s+(\w+)', content):
            keywords.append(("function", match.group(1)))

        # Extract TypeScript/JavaScript class names
        for match in re.finditer(r'(?:export\s+)?(?:class|interface|type)\s+(\w+)', content):
            keywords.append(("type", match.group(1)))

        # Extract constants (UPPER_CASE identifiers)
        for match in re.finditer(r'\b([A-Z_]{3,})\b', content):
            if not match.group(1).startswith('_'):
                keywords.append(("constant", match.group(1)))

        # Extract imports
        for match in re.finditer(r'(?:from|import)\s+[\w.]+', content):
            keywords.append(("import", match.group(0)))

        return keywords

    def generate_file_docs(self, file_info):
        """Generate comprehensive documentation for a single file"""
        filepath = Path(file_info["abs_path"])
        rel_path = file_info["path"]

        # Create folder structure in docs
        doc_folder = self.docs_path / Path(rel_path).parent
        doc_folder.mkdir(parents=True, exist_ok=True)

        filename = Path(rel_path).name
        docs_filename = f"{filename}_docs.md"
        kw_filename = f"{filename}_kw.md"

        # Handle binary files
        if file_info["is_binary"]:
            self.stats["files_binary"] += 1
            docs_content = self.generate_binary_file_doc(file_info)
            kw_content = self.generate_binary_file_keywords(file_info)
        else:
            try:
                with open(filepath, 'r', encoding='utf-8', errors='ignore') as f:
                    content = f.read()

                self.stats["files_readable"] += 1
                docs_content = self.generate_text_file_doc(file_info, content)
                kw_content = self.generate_text_file_keywords(file_info, content)
            except Exception as e:
                self.stats["errors"].append(f"Error reading {rel_path}: {str(e)}")
                self.stats["files_skipped"] += 1
                return

        # Write documentation files
        docs_path = doc_folder / docs_filename
        kw_path = doc_folder / kw_filename

        with open(docs_path, 'w', encoding='utf-8') as f:
            f.write(docs_content)
            self.stats["bytes_written"] += len(docs_content.encode('utf-8'))

        with open(kw_path, 'w', encoding='utf-8') as f:
            f.write(kw_content)
            self.stats["bytes_written"] += len(kw_content.encode('utf-8'))

        self.stats["docs_created"] += 2
        self.stats["words_generated"] += len(docs_content.split()) + len(kw_content.split())

    def generate_binary_file_doc(self, file_info):
        """Generate documentation for binary file"""
        rel_path = file_info["path"]
        size_mb = file_info["size"] / (1024 * 1024)

        return f"""# Binary File Documentation: {Path(rel_path).name}

## File Metadata
- **Path**: `{rel_path}`
- **Type**: Binary file
- **Size**: {file_info["size"]:,} bytes ({size_mb:.2f} MB)
- **Extension**: {Path(rel_path).suffix}

## Description
This is a binary file that cannot be directly transcribed as text.

## Suggested Handling
- This file should be treated as a binary asset
- For images: Can be viewed with image viewers
- For archives: Can be extracted with appropriate tools
- For compiled files: Part of the build artifacts

## Related Files
[MISSING: Automated detection not available for binary files]
"""

    def generate_binary_file_keywords(self, file_info):
        """Generate keyword file for binary"""
        rel_path = file_info["path"]
        filename = Path(rel_path).name

        return f"""# Keywords: {filename}

## Binary File
- **Filename**: {filename}
- **Type**: Binary
- **Extension**: {Path(rel_path).suffix}

No text keywords available for binary files.
"""

    def generate_text_file_doc(self, file_info, content):
        """Generate comprehensive documentation for text file"""
        rel_path = file_info["path"]
        filename = Path(rel_path).name
        lines = content.split('\n')
        line_count = len(lines)
        char_count = len(content)
        word_count = len(content.split())

        # Truncate very large files for display
        display_content = content
        if len(content) > 500000:  # 500KB limit for display
            display_content = content[:500000] + "\n\n[... Content truncated for display. Full file is " + f"{char_count:,} characters ...]"

        # File extension for code block
        ext = Path(rel_path).suffix.lstrip('.')
        if not ext:
            ext = 'text'

        # Detect file type
        file_type = self.detect_file_type(filename, content)

        # Extract structure
        structure_info = self.analyze_structure(content, file_type)

        doc = f"""# File Documentation: {filename}

## File Metadata
- **Path**: `{rel_path}`
- **Type**: {file_type}
- **Size**: {char_count:,} characters ({word_count:,} words, {line_count:,} lines)
- **Extension**: `.{ext}`

## Original Source

```{ext}
{display_content}
```

## High-Level Overview

{self.generate_overview(filename, content, file_type)}

## Detailed Walkthrough

{structure_info}

## Usage Examples

{self.generate_usage_examples(filename, content, file_type)}

## Performance & Security Notes

{self.generate_performance_security_notes(content, file_type)}

## Related Files

{self.generate_related_files(rel_path, content)}

## Testing

{self.generate_testing_notes(content, file_type)}

---
*Generated by Repository Book Generator v1.0.0*
"""
        return doc

    def generate_text_file_keywords(self, file_info, content):
        """Generate keyword index for text file"""
        rel_path = file_info["path"]
        filename = Path(rel_path).name

        keywords = self.extract_keywords(content, rel_path)
        self.stats["keywords_extracted"] += len(keywords)

        # Add to global index
        for kw_type, kw_name in keywords:
            self.global_keywords[kw_name].append({
                "file": rel_path,
                "type": kw_type
            })

        kw_doc = f"""# Keywords: {filename}

## Extracted Keywords

Total keywords: {len(keywords)}

"""

        # Group by type
        by_type = defaultdict(list)
        for kw_type, kw_name in keywords:
            by_type[kw_type].append(kw_name)

        for kw_type in sorted(by_type.keys()):
            kw_doc += f"\n### {kw_type.title()}s\n\n"
            for kw_name in sorted(set(by_type[kw_type])):
                kw_doc += f"- **{kw_name}**: Defined in {filename}\n"
                kw_doc += f"  - Link: [View in docs](./{filename}_docs.md)\n"

        return kw_doc

    def detect_file_type(self, filename, content):
        """Detect file type from filename and content"""
        ext = Path(filename).suffix.lower()

        type_map = {
            '.py': 'Python',
            '.js': 'JavaScript',
            '.ts': 'TypeScript',
            '.tsx': 'TypeScript/React',
            '.jsx': 'JavaScript/React',
            '.java': 'Java',
            '.go': 'Go',
            '.rs': 'Rust',
            '.c': 'C',
            '.cpp': 'C++',
            '.h': 'C/C++ Header',
            '.hpp': 'C++ Header',
            '.cs': 'C#',
            '.rb': 'Ruby',
            '.php': 'PHP',
            '.sh': 'Shell Script',
            '.bash': 'Bash Script',
            '.json': 'JSON',
            '.yaml': 'YAML',
            '.yml': 'YAML',
            '.xml': 'XML',
            '.html': 'HTML',
            '.css': 'CSS',
            '.md': 'Markdown',
            '.rst': 'reStructuredText',
            '.txt': 'Plain Text',
            '.toml': 'TOML',
            '.ini': 'INI Config',
            '.conf': 'Configuration',
            '.sql': 'SQL',
        }

        return type_map.get(ext, f'Text file ({ext})')

    def analyze_structure(self, content, file_type):
        """Analyze file structure"""
        structure = []

        # Python structure
        if 'Python' in file_type:
            classes = re.findall(r'class\s+(\w+).*?:', content)
            functions = re.findall(r'def\s+(\w+)', content)

            if classes:
                structure.append(f"### Classes ({len(classes)})\n")
                for cls in classes[:20]:  # Limit to first 20
                    structure.append(f"- `{cls}`\n")
                if len(classes) > 20:
                    structure.append(f"- ... and {len(classes) - 20} more\n")

            if functions:
                structure.append(f"\n### Functions ({len(functions)})\n")
                for func in functions[:20]:
                    structure.append(f"- `{func}()`\n")
                if len(functions) > 20:
                    structure.append(f"- ... and {len(functions) - 20} more\n")

        # TypeScript/JavaScript structure
        elif 'TypeScript' in file_type or 'JavaScript' in file_type:
            classes = re.findall(r'(?:export\s+)?class\s+(\w+)', content)
            functions = re.findall(r'(?:export\s+)?(?:function|const)\s+(\w+)', content)

            if classes:
                structure.append(f"### Classes ({len(classes)})\n")
                for cls in classes[:20]:
                    structure.append(f"- `{cls}`\n")

            if functions:
                structure.append(f"\n### Functions/Constants ({len(functions)})\n")
                for func in functions[:20]:
                    structure.append(f"- `{func}`\n")

        # JSON/YAML structure
        elif file_type in ['JSON', 'YAML']:
            try:
                if file_type == 'JSON':
                    data = json.loads(content)
                    if isinstance(data, dict):
                        structure.append(f"### Top-level keys ({len(data)})\n")
                        for key in list(data.keys())[:20]:
                            structure.append(f"- `{key}`\n")
            except:
                structure.append("Structure analysis not available (parsing error)\n")

        if not structure:
            structure.append("No structured elements detected or file type not specifically analyzed.\n")

        return ''.join(structure)

    def generate_overview(self, filename, content, file_type):
        """Generate high-level overview"""
        lines = len(content.split('\n'))

        overview = f"This is a {file_type} file with {lines:,} lines. "

        # Add context based on filename patterns
        if 'test' in filename.lower():
            overview += "This appears to be a test file. "
        elif 'config' in filename.lower() or filename.endswith(('.json', '.yaml', '.yml', '.toml', '.ini')):
            overview += "This appears to be a configuration file. "
        elif filename.startswith('__'):
            overview += "This is a special Python module file. "
        elif filename == 'README.md':
            overview += "This is the repository README file. "
        elif filename == 'setup.py' or filename == 'pyproject.toml':
            overview += "This is a Python package configuration file. "

        # Check for docstrings/comments at top
        first_lines = '\n'.join(content.split('\n')[:10])
        if '"""' in first_lines or "'''" in first_lines or '/*' in first_lines:
            overview += "The file includes documentation at the top. "

        return overview

    def generate_usage_examples(self, filename, content, file_type):
        """Generate usage examples"""
        examples = []

        if 'Python' in file_type:
            examples.append("```python\n# Import and use this module\nimport " + Path(filename).stem + "\n```")
        elif 'JavaScript' in file_type or 'TypeScript' in file_type:
            examples.append("```javascript\n// Import this module\nimport { } from './" + filename + "';\n```")
        else:
            examples.append("Usage examples depend on file type and context.")

        return '\n'.join(examples)

    def generate_performance_security_notes(self, content, file_type):
        """Generate performance and security notes"""
        notes = []

        # Check for potential security issues
        if 'eval(' in content:
            notes.append("- **Security**: File contains `eval()` which can be a security risk")
        if 'exec(' in content:
            notes.append("- **Security**: File contains `exec()` which should be used carefully")
        if re.search(r'password\s*=\s*["\']', content, re.IGNORECASE):
            notes.append("- **Security**: File may contain hardcoded passwords - should be reviewed")
        if 'subprocess.call' in content or 'subprocess.run' in content:
            notes.append("- **Security**: File executes external commands - ensure proper validation")

        # Check for performance patterns
        if 'sleep(' in content:
            notes.append("- **Performance**: File contains sleep/wait calls")
        if re.search(r'for\s+\w+\s+in\s+.*:\s*\n\s+for\s+', content):
            notes.append("- **Performance**: File contains nested loops - review for optimization")

        if not notes:
            notes.append("No specific performance or security concerns detected by automated analysis.")

        return '\n'.join(notes)

    def generate_related_files(self, rel_path, content):
        """Generate related files section"""
        related = []

        # Extract imports
        imports = re.findall(r'from\s+([\w.]+)\s+import', content)
        imports += re.findall(r'import\s+([\w.]+)', content)

        if imports:
            related.append("### Imported Modules\n")
            for imp in set(imports[:10]):
                related.append(f"- `{imp}`\n")
        else:
            related.append("No imports detected or analysis not applicable for this file type.")

        return ''.join(related)

    def generate_testing_notes(self, content, file_type):
        """Generate testing notes"""
        if 'test' in content.lower() or 'pytest' in content.lower():
            return "This file contains test code or test-related functionality."
        elif 'Python' in file_type:
            return "To test this module, create a test file and use pytest:\n```bash\npytest test_<module_name>.py\n```"
        else:
            return "Testing approach depends on file type and project setup."

    def process_all_files(self, files):
        """Process all files in batches"""
        total = len(files)

        for i, file_info in enumerate(files):
            if (i + 1) % 10 == 0 or i == 0:
                self.log_progress(f"Processing file {i+1}/{total}: {file_info['path']}")

            self.generate_file_docs(file_info)

            # Periodic progress save
            if (i + 1) % 50 == 0:
                self.save_intermediate_stats(i + 1, total)

    def save_intermediate_stats(self, current, total):
        """Save intermediate statistics"""
        stats_path = self.internal_path / "stats_intermediate.json"
        stats = {
            **self.stats,
            "progress": f"{current}/{total}",
            "timestamp": datetime.now().isoformat()
        }
        with open(stats_path, 'w') as f:
            json.dump(stats, f, indent=2)

    def generate_manifest(self, git_info):
        """Generate manifest.json"""
        manifest = {
            "generator_version": "1.0.0",
            "repo_source": git_info["repo_url"],
            "repo_fingerprint": git_info["commit_sha"],
            "generation_timestamp": datetime.now().isoformat(),
            **self.stats
        }

        manifest_path = self.docs_path / "manifest.json"
        with open(manifest_path, 'w') as f:
            json.dump(manifest, f, indent=2)

        self.log_progress("Generated manifest.json")
        return manifest

def main():
    print("="*80)
    print("REPOSITORY BOOK GENERATOR - Full Documentation")
    print("="*80)

    generator = RepoBookGenerator("/home/user/graphrag")

    # Step 1: Bootstrap
    print("\n" + "="*80)
    print("STEP 1 & 2: Bootstrap and Scan")
    print("="*80)
    git_info = generator.get_git_info()
    print(f"Repository: {git_info['repo_url']}")
    print(f"Commit SHA: {git_info['commit_sha']}")

    files, folders = generator.scan_files()

    # Step 3: Process all files
    print("\n" + "="*80)
    print("STEP 3: Per-File Documentation Generation")
    print("="*80)
    print(f"Generating documentation for {len(files)} files...")

    generator.process_all_files(files)

    # Generate manifest
    print("\n" + "="*80)
    print("Finalizing")
    print("="*80)
    manifest = generator.generate_manifest(git_info)

    print("\n" + "="*80)
    print("DOCUMENTATION GENERATION COMPLETE")
    print("="*80)
    print(f"Files scanned: {manifest['files_scanned']}")
    print(f"Files readable: {manifest['files_readable']}")
    print(f"Files binary: {manifest['files_binary']}")
    print(f"Docs created: {manifest['docs_created']}")
    print(f"Keywords extracted: {manifest['keywords_extracted']}")
    print(f"Words generated: {manifest['words_generated']:,}")
    print(f"Bytes written: {manifest['bytes_written']:,}")
    print(f"Errors: {len(manifest['errors'])}")

    if manifest['errors']:
        print("\nFirst 10 errors:")
        for error in manifest['errors'][:10]:
            print(f"  - {error}")

    # Output JSON summary
    summary = {
        "repo_source": git_info["repo_url"],
        "repo_fingerprint": git_info["commit_sha"],
        "files_scanned": manifest["files_scanned"],
        "docs_created": manifest["docs_created"],
        "words_estimated": manifest["words_generated"],
        "bytes_written": manifest["bytes_written"],
        "errors": manifest["errors"][:10] if manifest["errors"] else []
    }

    print("\n" + "="*80)
    print("JSON SUMMARY")
    print("="*80)
    print(json.dumps(summary, indent=2))

if __name__ == "__main__":
    main()

```

## High-Level Overview

This is a Python file with 657 lines. The file includes documentation at the top. 

## Detailed Walkthrough

### Classes (1)
- `RepoBookGenerator`

### Functions (22)
- `__init__()`
- `get_git_info()`
- `scan_files()`
- `is_binary_file()`
- `log_progress()`
- `extract_keywords()`
- `generate_file_docs()`
- `generate_binary_file_doc()`
- `generate_binary_file_keywords()`
- `generate_text_file_doc()`
- `generate_text_file_keywords()`
- `detect_file_type()`
- `analyze_structure()`
- `generate_overview()`
- `generate_usage_examples()`
- `generate_performance_security_notes()`
- `generate_related_files()`
- `generate_testing_notes()`
- `process_all_files()`
- `save_intermediate_stats()`
- ... and 2 more


## Usage Examples

```python
# Import and use this module
import generate_docs_full
```

## Performance & Security Notes

- **Security**: File contains `eval()` which can be a security risk
- **Security**: File contains `exec()` which should be used carefully
- **Security**: File executes external commands - ensure proper validation
- **Performance**: File contains sleep/wait calls

## Related Files

### Imported Modules
- `collections`
- `subprocess`
- `datetime`
- `re`
- `Path`
- `os`
- `mimetypes`
- `json`
- `pathlib`
- `hashlib`


## Testing

This file contains test code or test-related functionality.

---
*Generated by Repository Book Generator v1.0.0*
