# Smart CSV Cleaner

Review messy exports before opening them in Excel. This single HTML file runs locally with no installation, analytics or external dependencies.

**[Download Smart CSV Cleaner](https://raw.githubusercontent.com/aimens-archive/data-analytics-portfolio/main/smart-csv-cleaner/Smart-CSV-Cleaner.html)** · If the link displays code, save the page as `Smart-CSV-Cleaner.html` using Ctrl+S. Open the saved file in a modern browser.

## Try a two-minute audit

1. Select **Try sample data**. Seven synthetic order records include a blank row, a repeated order and inconsistent dates.
2. Pick **Order Date**. In unambiguous mode, 22/01/2025 becomes 2025-01-22. The ambiguous 03/04/2025 and impossible 31/02/2025 stay unchanged. Only choose day or month first if you know the source convention.
3. Compare **Original** and **Changed or removed**. Click a green cell for the previous value. Decide whether the repeated order is a true duplicate. Enable duplicate removal to keep five rows in this example.
4. Save the data and an optional JSON audit report. Search and pagination affect only the preview. Your original file is untouched.

## Decisions and limits

- Reads comma, tab, pipe and semicolon data, including quoted line breaks and escaped quotes. Detection uses a sample. Verify the separator, headers and encoding before relying on the output. UTF-8 is tried first with a Windows-1252 fallback and BOM support for UTF-16.
- Outer whitespace and empty rows are removed by default. You can disable either rule. Duplicate removal compares all fields after transformations and keeps the first occurrence. Blank rows are handled separately. Missing-value markers are opt-in because N/A can be a genuine label.
- Empty or duplicate headers get unique names automatically. Uneven records are padded on the right. Check alignment manually. Broken quoting blocks export. Only one date column can be normalized per pass.
- CSV output uses UTF-8 BOM, comma separators and CRLF records. Default formula protection prefixes suspicious values with an apostrophe. This changes those exported fields and is not a guarantee against every spreadsheet interpretation. For untrusted files, inspect the data first.
- **Excel XML** uses SpreadsheetML 2003, not XLSX. Open it from Excel and save as XLSX if needed. All cells are text to retain leading zeros and avoid executing formulas. Convert numeric columns intentionally in Excel.
- The JSON report includes headers, rules, counts and affected record numbers. Keep it private if headers contain sensitive information. Counts for unresolved dates and duplicates include records reviewed before removal.
- Limits per file are 8 MiB, 65,000 records including the header, 256 columns and 500,000 cells. Large files can slow the browser. There is no server or saved session.

## Browser checks

From this directory in a Python 3.10+ environment:

```sh
python -m pip install playwright
python -m playwright install chromium
python test_cleaner.py
```

The test exercises file import, invalid quoting, duplicate detection, date handling, search and all three downloads. Python is only needed for testing.

Built with AI assistance. Feedback is welcome through GitHub issues. Include a small fictional example, your expected output and your browser version. Please leave private data out of reports.
