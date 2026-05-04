# Test Automation UI - Assignment 1

This project contains the Playwright automation script and manual test cases for ITPM Assignment 1 Option 2.

## Files Included

- `image_preview_test.py` - Playwright automation script for preview verification
- `execution_results.csv` - Automated test execution results
- `Manual Test Cases for Option 2.xlsx` - Completed manual test cases for all 35 scenarios
- `results/preview_pass.png` - Screenshot captured by the automation script
- `sample.png` - Default PNG file used by the automation script

## Setup

1. Make sure Python 3.11 or 3.12 is installed on your machine

2. Open Command Prompt and navigate to the project folder:
```powershell
   cd path\to\test_automation_ui
```

3. Install required packages:
```powershell
   python -m pip install -U pip
   python -m pip install playwright openpyxl
   python -m playwright install chromium
```

## Run the Automated Test

```powershell
python image_preview_test.py --url "https://www.pixelssuite.com/convert-to-png" --slow-mo-ms 2000
```

## Expected Results

- `execution_results.csv` will contain one header row and one result row showing PASS
- `results/preview_pass.png` will be created showing a screenshot of the preview page

## Notes

- The script uploads `sample.png` to the Image Format Conversion page on pixelssuite.com
- It checks whether an image preview appears after upload
- The result is saved automatically to `execution_results.csv`
- The remaining 35 test cases are documented manually in the Excel file