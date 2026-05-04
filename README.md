# Test Automation UI - Assignment 1

This project contains the Playwright automation script and manual test case file for ITPM Assignment 1 Option 2.

## Files included

- `image_preview_test.py` - Playwright automation script for preview verification
- `execution_results.csv` - Automated execution results output
- `Manual Test Cases for Option 2.xlsx` - Manual test case template completed for all required scenarios
- `results/preview_pass.png` - Screenshot saved by the automation script
- `sample.png` - Default PNG file used by the automation script
- `Automation Steps - Option 2.pdf` - Automation instructions
- `Assignment 1 - Option 2 - For students not familiar with Sinhala.pdf` - Assignment brief

## Setup

1. Open PowerShell in the project folder:
   ```powershell
   cd "C:\Users\Almeda\Desktop\Y3 S2\ITPM\Assignment 1\test_automation_ui"
   ```

2. Activate the virtual environment:
   ```powershell
   & .\.venv\Scripts\Activate.ps1
   ```

3. Install required packages if needed:
   ```powershell
   python -m pip install -U pip
   python -m pip install playwright openpyxl
   python -m playwright install chromium
   ```

## Run the automated test

```powershell
python image_preview_test.py
```

## Expected results

- `execution_results.csv` should contain one header row and one automated result row
- `results/preview_pass.png` should be created showing the preview upload page

## Notes

- The script uploads `sample.png` to the configured URL and verifies the preview appears
- The assignment requires one automated scenario and the remaining test cases documented manually in the Excel file
