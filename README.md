# asdf-csv-cleaner

[asdf](https://asdf-vm.com/) plugin for CSV Cleaner Lite (free): clean messy
CSV files locally — trim whitespace, drop empty rows, remove duplicate rows,
and lowercase email columns. Runs locally with Python 3.10+; no uploads, no
dependencies.

## Install

```bash
asdf plugin add csv-cleaner https://github.com/bailey3039/asdf-csv-cleaner
asdf install csv-cleaner 0.1.2
asdf global csv-cleaner 0.1.2
csv-cleaner --input messy.csv --output cleaned.csv
```

Version 0.1.2 is the current PyPI `csv-cleaner-lite` release (the plugin
downloads the PyPI sdist and verifies its sha256 before installing).
Version 0.1.0 remains available for rollback. The free lite limit is
50 rows per run; runs over the limit print the upgrade entry below.

If your asdf checkout does not preserve executable bits on plugin scripts,
run once after `plugin add`:

```bash
chmod +x "$(asdf where csv-cleaner 2>/dev/null || echo ~/.asdf/plugins/csv-cleaner)"/bin/* 2>/dev/null || chmod +x ~/.asdf/plugins/csv-cleaner/bin/*
```

## Free lite vs full toolkit

This plugin installs the free lite CLI (single-file cleaner above).

The full CSV Cleaner Toolkit ($19) adds the browser tool suite
(delimiter conversion, column extract/reorder, merge/split, find-replace,
and more): https://payhip.com/b/QKy7D?utm_campaign=asdf_csv

Also available via Homebrew (`brew tap bailey3039/tap && brew install
csv-cleaner`), PyPI (`pip install csv-cleaner-lite`), and crates.io
(`cargo install csv-cleaner-lite`).

Bundle: InvoiceSheet + CSV Cleaner Toolkit $39 https://bailey3039.gumroad.com/l/pfjeif?utm_source=github&utm_medium=referral&utm_campaign=bundle_cross_sell
