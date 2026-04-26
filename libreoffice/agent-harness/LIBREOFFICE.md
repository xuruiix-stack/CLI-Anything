# LibreOffice CLI -- Standard Operating Procedure

## Overview

LibreOffice has a powerful headless CLI for batch conversion, document processing, and automation — **no GUI required**. Installed on N100 at `/usr/bin/libreoffice` (version 24.2.7.2).

## Architecture

- **Binary**: `/usr/bin/soffice` or `/usr/bin/libreoffice` (same executable)
- **Headless mode**: `--headless` — runs without GUI, suitable for servers/automation
- **Python UNO bridge**: `python3 -c "import uno"` — available if `python3-lo-uno` or LibreOffice Python is set up
- **Output**: Real ODF/DOCX/XLSX/PDF files

## Key Capabilities

| Capability | Command |
|------------|---------|
| Batch convert to PDF | `libreoffice --headless --convert-to pdf --outdir /output *.docx` |
| Batch convert to ODT | `libreoffice --headless --convert-to odt --outdir /output *.doc` |
| Convert single file | `libreoffice --headless --convert-to pdf /path/to/file.docx` |
| Specify output dir | `--outdir /path/to/dir` |
| Convert images too | `--convert-images-to` |
| Filter-specific convert | `--convert-to pdf:writer_pdf_Export` |

## Common Workflows

### Convert DOCX to PDF
```bash
libreoffice --headless --convert-to pdf --outdir /tmp /path/to/document.docx
```

### Batch convert all Word docs in folder to PDF
```bash
libreoffice --headless --convert-to pdf --outdir /tmp/converted /path/to/*.docx
```

### Convert to ODT (LibreOffice native format)
```bash
libreoffice --headless --convert-to odt --outdir /tmp /path/to/file.doc
```

### Convert Excel to ODS
```bash
libreoffice --headless --convert-to ods --outdir /tmp /path/to/spreadsheet.xlsx
```

### Convert to PDF with specific filter
```bash
libreoffice --headless --convert-to pdf:writer_pdf_Export --outdir /tmp /path/to/file.docx
```

### Convert and include images in output
```bash
libreoffice --headless --convert-to pdf --convert-images-to --outdir /tmp /path/to/file.docx
```

### Open and resave as different format (implicit)
```bash
libreoffice --headless --convert-to xlsx --outdir /tmp /path/to/file.ods
```

### Use macro on command line (with socket)
```bash
libreoffice --headless "macro:///Standard.Module1.MyMacro(/path/to/file.odt)"
```

### Convert all files in current directory to PDF (with subfolders)
```bash
find . -name "*.doc" -o -name "*.docx" -o -name "*.xls" -o -name "*.xlsx" | \
  xargs -I {} libreoffice --headless --convert-to pdf --outdir ./converted {}
```

## Filter Names Reference

| Format | Filter Name |
|--------|-------------|
| PDF | `writer_pdf_Export` |
| ODT | `writer8` |
| DOCX | `MS Word 2007 XML` |
| XLSX | `Calc MS Excel 2007 XML` |
| ODS | `calc8` |
| PPTX | `Impress MS PowerPoint 2007 XML` |
| ODP | `impress8` |
| HTML | `HTML (StarWriter)` / `calc_html` |
| CSV (from Calc) | `text - txt - csv (StarCalc)` |

## Settings for Automation

```bash
# Skip startup wizard, don't restore previous session
libreoffice --headless --nodefault --nofirststartwizard --norestore \
  --convert-to pdf --outdir /tmp /path/to/file.docx
```

## Environment Variables

| Variable | Effect |
|----------|--------|
| `HOME=/tmp` | Run in temp home (avoids lock files) |
| `TMPDIR=/tmp` | Temp directory |
| `SAL_USE_VCLPLUGIN=svp` | Use svp (headless) plugin |

## Troubleshooting

**Lock file issues**: Set `HOME=/tmp` to avoid `~/.config/libreoffice` locks

**Port conflicts**: UNO socket uses port 2002-2004; `--accept` lets you specify

**Permission denied on convert**: Ensure output dir is writable

**Segfault on some DOC files**: Try `--infilter="Microsoft Word 2007-2019"` or install `libreoffice-writer-noconv` for legacy filters

## Running

```bash
# Check version
libreoffice --version

# Show full help
libreoffice --help

# Show filter-specific help
libreoffice --helpwriter
libreoffice --helpcalc
libreoffice --helpimpress
```
