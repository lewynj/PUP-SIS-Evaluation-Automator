<div align="center">

  <img src="assets/header.png" alt="PUP SIS Evaluation Automator" width="380" />

  <h1>PUP SIS Evaluation Automator</h1>

  <p><strong>Fill out the PUP SIS faculty evaluation in seconds, not minutes.</strong></p>

  <p>
    <img src="https://img.shields.io/badge/JavaScript-Browser_Console-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
    <img src="https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge" alt="Status" />
    <img src="https://img.shields.io/badge/Purpose-Educational-blue?style=for-the-badge" alt="Purpose" />
  </p>

</div>

---

## Overview

Clicking dozens of radio buttons for every faculty evaluation gets old fast. This lightweight JavaScript snippet does it for you. It finds the rating options (1 to 5) on the survey page, selects your chosen score, and submits the form.

> [!WARNING]
> **Disclaimer:** This project is for educational purposes only. Always review your answers before submitting.

## Features

- **Universal selection:** Picks answers by value instead of fixed IDs, so it works across different survey sections.
- **Auto-submit:** Searches for the green **Submit** button and clicks it for you.
- **Error handling:** Skips missing questions instead of crashing.

## Quick Start

### 1. Copy the script

Open the [raw script](https://raw.githubusercontent.com/lewynj/PUP-SIS-Evaluation-Automator/refs/heads/main/eval-script.js), press `Ctrl + A` to select everything, then `Ctrl + C` to copy it.

### 2. Open your evaluation form

1. Log in to the **PUP SIS Portal**.
2. Go to your survey.
3. Click **Evaluate Now** next to a faculty member's name.

### 3. Run the script

1. Press `F12` to open developer tools, then click the **Console** tab.
2. If the browser asks, type `allow pasting` and press `Enter`.
3. Paste the script you copied.
4. Find the line `rating = 5` and replace `5` with your chosen score (1 to 5).
5. Press `Enter` to run it.

## Configuration

| Setting  | Default | Description                                  |
| -------- | ------- | -------------------------------------------- |
| `rating` | `5`     | The score applied to every question (1 to 5) |

Example:

```js
rating = 4; // selects "4" for every question
```

## Troubleshooting

| Problem                    | Fix                                                              |
| -------------------------- | ---------------------------------------------------------------- |
| Can't paste into console   | Type `allow pasting`, press `Enter`, then paste again.           |
| Some answers aren't picked | Check them by hand. The page layout may have changed.            |
| Form didn't submit         | Click the green **Submit** button yourself.                      |

## Contributing

Issues and pull requests are welcome. If the SIS layout changes and the script breaks, please open an issue with details.

## Disclaimer

This tool is not affiliated with or endorsed by PUP. You are responsible for how you use it and for the answers you submit.
