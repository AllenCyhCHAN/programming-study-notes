# Linux Shell Script Notes

## Basics

- Shell script = executable text file with commands; shebang line: `#!/bin/bash` (or `#!/usr/bin/env bash`).
- Run: `chmod +x script.sh` then `./script.sh`, or `bash script.sh`.
- Variables: `VAR=value` (no spaces); use `$VAR` or `${VAR}`. Quote to avoid word-splitting: `"$VAR"`.
- Conditionals: `if [ condition ]; then ... fi`. Loops: `for`, `while`. Functions: `name() { ... }`.

## sed (Stream EDitor)

**sed** edits a stream of text line-by-line without opening the file in an editor. Often used for search-and-replace, delete lines, or print matching lines.

- **Substitute:** `sed 's/old/new/' file` — replace first occurrence per line; `s/old/new/g` for all (global).
- **In-place edit:** `sed -i 's/old/new/g' file` (GNU); macOS: `sed -i '' 's/old/new/g' file`.
- **Delete lines:** `sed '/pattern/d'` deletes lines matching pattern; `sed '3d'` deletes line 3.
- **Print:** `sed -n '/pattern/p'` prints only matching lines (like grep).
- **Multiple commands:** `sed -e 's/a/A/' -e 's/b/B/'` or `sed 's/a/A/; s/b/B/'`.

Example: replace "foo" with "bar" in all .txt files:  
`sed -i 's/foo/bar/g' *.txt`
