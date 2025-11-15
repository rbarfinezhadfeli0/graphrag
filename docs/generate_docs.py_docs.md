# File Documentation: generate_docs.py

## File Metadata
- **Path**: `generate_docs.py`
- **Type**: Python
- **Size**: 5,833 characters (468 words, 183 lines)
- **Extension**: `.py`

## Original Source

```py
#!/usr/bin/env python3
"""
Repository Book Generator
Generates comprehensive documentation for the entire repository
"""

import os
import json
import hashlib
import mimetypes
import subprocess
from pathlib import Path
from datetime import datetime
from collections import defaultdict
import re

class RepoBookGenerator:
    def __init__(self, repo_path, docs_path="docs"):
        self.repo_path = Path(repo_path)
        self.docs_path = self.repo_path / docs_path
        self.internal_path = self.docs_path / ".internal"
        self.progress_log_path = self.internal_path / "progress.log"

        # Stats
        self.stats = {
            "files_scanned": 0,
            "files_readable": 0,
            "files_binary": 0,
            "files_skipped": 0,
            "docs_created": 0,
            "errors": []
        }

        # Binary file extensions
        self.binary_extensions = {
            '.png', '.jpg', '.jpeg', '.gif', '.ico', '.svg', '.bmp',
            '.pdf', '.zip', '.tar', '.gz', '.bz2', '.xz', '.7z',
            '.exe', '.dll', '.so', '.dylib', '.pyc', '.pyo',
            '.woff', '.woff2', '.ttf', '.eot', '.otf'
        }

        # Initialize
        self.internal_path.mkdir(parents=True, exist_ok=True)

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

        for root, dirs, filenames in os.walk(self.repo_path):
            # Skip .git and docs directories
            dirs[:] = [d for d in dirs if d not in ['.git', 'docs']]

            for filename in filenames:
                filepath = Path(root) / filename
                rel_path = filepath.relative_to(self.repo_path)

                try:
                    file_stat = filepath.stat()
                    file_info = {
                        "path": str(rel_path),
                        "size": file_stat.st_size,
                        "mtime": file_stat.st_mtime,
                        "is_binary": self.is_binary_file(filepath)
                    }
                    files.append(file_info)
                    self.stats["files_scanned"] += 1
                except Exception as e:
                    self.stats["errors"].append(f"Error scanning {rel_path}: {str(e)}")

        # Save file list
        with open(self.internal_path / "file_list.json", "w") as f:
            json.dump(files, f, indent=2)

        print(f"Scanned {len(files)} files")
        return files

    def is_binary_file(self, filepath):
        """Check if file is binary"""
        # Check extension first
        if filepath.suffix.lower() in self.binary_extensions:
            return True

        # Check mime type
        mime_type, _ = mimetypes.guess_type(str(filepath))
        if mime_type and not mime_type.startswith('text'):
            return True

        # Try reading first 8KB to detect binary
        try:
            with open(filepath, 'rb') as f:
                chunk = f.read(8192)
                if b'\x00' in chunk:  # Null bytes indicate binary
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

    def generate_manifest(self, git_info, files):
        """Generate manifest.json"""
        manifest = {
            "generator_version": "1.0.0",
            "repo_source": git_info["repo_url"],
            "repo_fingerprint": git_info["commit_sha"],
            "generation_timestamp": datetime.now().isoformat(),
            "files_scanned": self.stats["files_scanned"],
            "files_readable": self.stats["files_readable"],
            "files_binary": self.stats["files_binary"],
            "files_skipped": self.stats["files_skipped"],
            "docs_created": self.stats["docs_created"],
            "errors": self.stats["errors"]
        }

        manifest_path = self.docs_path / "manifest.json"
        with open(manifest_path, 'w') as f:
            json.dump(manifest, f, indent=2)

        self.log_progress(f"Generated manifest.json")
        return manifest

def main():
    generator = RepoBookGenerator("/home/user/graphrag")

    # Step 1: Bootstrap - get git info
    print("=" * 60)
    print("STEP 1: Bootstrap")
    print("=" * 60)
    git_info = generator.get_git_info()
    print(f"Repository: {git_info['repo_url']}")
    print(f"Commit SHA: {git_info['commit_sha']}")

    # Step 2: Scan files
    print("\n" + "=" * 60)
    print("STEP 2: Scan Files")
    print("=" * 60)
    files = generator.scan_files()

    # Generate initial manifest
    manifest = generator.generate_manifest(git_info, files)

    print("\n" + "=" * 60)
    print("BOOTSTRAP COMPLETE")
    print("=" * 60)
    print(f"Files scanned: {manifest['files_scanned']}")
    print(f"Manifest saved to: docs/manifest.json")

if __name__ == "__main__":
    main()

```

## High-Level Overview

This is a Python file with 183 lines. The file includes documentation at the top. 

## Detailed Walkthrough

### Classes (1)
- `RepoBookGenerator`

### Functions (7)
- `__init__()`
- `get_git_info()`
- `scan_files()`
- `is_binary_file()`
- `log_progress()`
- `generate_manifest()`
- `main()`


## Usage Examples

```python
# Import and use this module
import generate_docs
```

## Performance & Security Notes

No specific performance or security concerns detected by automated analysis.

## Related Files

### Imported Modules
- `collections`
- `subprocess`
- `datetime`
- `Path`
- `os`
- `mimetypes`
- `json`
- `pathlib`
- `hashlib`


## Testing

To test this module, create a test file and use pytest:
```bash
pytest test_<module_name>.py
```

---
*Generated by Repository Book Generator v1.0.0*
