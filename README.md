# PUP-SIS-Evaluation-Automator

A lightweight JavaScript snippet that automates filling out faculty evaluation surveys on the PUP Student Information System (SIS) portal. It selects your chosen rating (1 to 5) across survey sections and handles form submission directly from the browser console.

> **Disclaimer:** For educational purposes only. Always review your selected ratings and answers before final submission.

## Features

- **Value-Based Selection:** Targets radio buttons by rating value rather than static IDs, keeping it compatible across different survey sections.
- **Auto-Submit:** Uses a fallback search to locate and click the green Submit button automatically.
- **Safe Error Handling:** Skips missing or unmatched questions without crashing the script.
- **Zero Dependencies:** Runs directly in the browser console with no extensions or installations required.

## Quick Start

1. Open the raw script file: [eval-script.js](https://raw.githubusercontent.com/lewynj/PUP-SIS-Evaluation-Automator/refs/heads/main/eval-script.js).
2. Press `Ctrl+A` to select all, then `Ctrl+C` to copy it to your clipboard.
3. Log in to the PUP SIS Portal and navigate to your evaluation survey.
4. Click **Evaluate Now** next to the faculty member you want to evaluate.
5. Open Developer Tools by pressing `F12` (or `Ctrl+Shift+I`) and go to the **Console** tab.
6. If the browser blocks pasting, type `allow pasting` and press `Enter`.
7. Paste the copied script into the console.
8. Locate the line `rating = 5` and change `5` to your preferred score (`1` to `5`).
9. Press `Enter` to run the script and submit the form.

## Usage Notes

- Run the script separately for each faculty evaluation page.
- Verify the raw script URL above points to your active branch and filename if you rename or move `eval-script.js`.
