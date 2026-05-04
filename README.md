# IT23417748 - Chat Translator Test Automation

## Overview
This is an automated test automation script for the **Pixels Suite Chat Translator** web application. It reads test cases from an Excel file, inputs Singlish (English-written Sinhala) text into the translator, and compares the actual output with expected translations.

## What It Does
- **Automates browser testing** using Playwright (headless or visible)
- **Reads test cases** from an Excel spreadsheet
- **Inputs test data** into the translator's input field
- **Collects actual outputs** from the translator
- **Compares results** with expected outputs
- **Records pass/fail status** back into the Excel file
- **Handles UI interactions** automatically (clicking buttons, clearing fields, etc.)

## Features
- Automatically detects header row and column positions in Excel
- Handles merged cells in Excel properly
- Retries output collection if initial result is empty
- Dismisses overlay dialogs automatically
- Supports both visible and headless browser modes
- Configurable wait times and retry attempts
- Saves progress periodically during test execution
- Auto-detects chat translator UI elements

## Installation

### Requirements
- Python 3.7+
- pip (Python package manager)

### Dependencies
Install required packages:
```bash
pip install playwright openpyxl
```

Install Playwright browsers:
```bash
playwright install chromium
```

## Usage

### Basic Usage
```bash
python IT23417748.py --excel "IT23417748 .xlsx" --headless
```

### With Visible Browser (Watch the testing)
```bash
python IT23417748.py --excel "IT23417748 .xlsx"
```

### Command-Line Arguments

| Argument | Default | Description |
|----------|---------|-------------|
| `--excel` | `IT23417748.xlsx` | Path to the Excel file with test cases |
| `--sheet` | `Test Cases` | Name of the worksheet to use |
| `--header-row` | Auto-detect | Row number containing column headers (1-indexed) |
| `--max-header-scan-rows` | 30 | Maximum rows to scan for detecting header row |
| `--input-col` | Auto-detect | Input column name |
| `--expected-col` | Auto-detect | Expected output column name |
| `--actual-col` | `Actual output` | Column name for actual results |
| `--status-col` | `Status` | Column name for PASS/FAIL status |
| `--url` | https://www.pixelssuite.com/chat-translator | Website URL to test |
| `--output` | Same as input | Output file path (defaults to input file) |
| `--save-every` | 10 | Save progress after every N rows |
| `--headless` | False | Run in headless mode (no browser UI) |
| `--wait-ms` | 3000 | Milliseconds to wait for translator output |
| `--retries` | 8 | Number of retry attempts to collect output |
| `--retry-wait-ms` | 1000 | Wait time between retries (milliseconds) |
| `--type-delay-ms` | 10 | Delay between keystrokes (milliseconds) |
| `--timeout-ms` | 60000 | Page load timeout (milliseconds) |
| `--slow-mo-ms` | 0 | Slow motion mode (milliseconds between actions) |
| `--keep-open` | True | Keep browser open after completion |

### Examples

**Run with custom input/expected columns:**
```bash
python IT23417748.py --input-col "Singlish" --expected-col "Sinhala"
```

**Run with slower interactions (debugging):**
```bash
python IT23417748.py --type-delay-ms 100 --slow-mo-ms 500
```

**Run with specific URL:**
```bash
python IT23417748.py --url "https://example.com/translator"
```

## Excel File Format

The script expects an Excel file with:
- **Input Column**: Contains Singlish text to be translated (auto-detected from common names: "Input", "Singlish Input", "Text", etc.)
- **Expected Output Column**: Contains the expected Sinhala translation (auto-detected from: "Expected output", "Sinhala", "Expected", etc.)
- **Status Column**: Will be populated with "PASS", "FAIL", or "COLLECTED"
- **Actual output Column**: Will be populated with the translator's output

The script automatically:
- Finds the header row by searching for column patterns
- Creates missing columns if needed
- Handles merged cells properly

## Test Results

### Output Statuses
- **PASS**: Actual output matches expected output (exact string comparison)
- **FAIL**: Actual output differs from expected output
- **COLLECTED**: Output was collected but no expected value to compare
- **UI Error**: Error occurred during browser interaction

### Results File
Results are saved back to the Excel file with:
- Actual output in the "Actual output" column
- Pass/Fail status in the "Status" column

## Common Issues

### "Error: File not found"
Ensure the Excel file path is correct and the file exists in the specified location.

### "Could not find Chat UI locators"
The web application UI may have changed. The script uses multiple strategies to find input/output fields:
1. Placeholder text matching ("English", "Sinhala")
2. Keyword matching in placeholders
3. Fallback to first two visible textareas

### Headless Mode Issues
If testing in headless mode shows failures, try running without `--headless` to watch the browser interactions and identify UI issues.

### Timeout Issues
If pages load slowly, increase timeout values:
```bash
python IT23417748.py --timeout-ms 90000 --wait-ms 5000
```

## Bug Fixes Applied
- Fixed `__file__` variable (was incorrectly named `_file_`)
- Fixed `__name__` variable (was incorrectly named `_name_`)

## Performance Tips
- Use `--headless` mode for faster execution (no UI rendering)
- Adjust `--type-delay-ms` to balance speed vs. reliability (lower = faster)
- Reduce `--retries` if outputs are consistently fast
- Use `--slow-mo-ms` only for debugging (slows down execution)

## Support
For issues or questions, check:
- Excel file format and column headers
- URL accessibility and network connectivity
- Browser compatibility (Chrome/Chromium is required)
- Console output for detailed error messages

## Test Summary
**Last Run:**
- Total rows tested: 50
- Status: Completed successfully
- Results saved to: `IT23417748 .xlsx`

---
Generated: May 5, 2026
