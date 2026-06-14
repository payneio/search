# search

Manage self-contained, searchable collections of files.

Initialize a collection in a directory, scan and index its files, then run
full-text queries against them — all stored locally alongside the files.

## Usage

```bash
search init ./docs --name notes   # Create a collection
search scan ./docs                # Discover files
search index ./docs               # Build the search index
search query "quarterly report"   # Search the collection
search query "report" --tag work  # Filter by tag
```

Run `search <command> --help` for per-command options.

## Install

```bash
uv tool install --editable .
```

## License

Copyright (C) 2026 Paul Payne. Licensed under the GNU AGPLv3 — see [LICENSE](LICENSE).
