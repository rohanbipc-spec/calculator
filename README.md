# Calculator

A standalone, zero-dependency HTML/CSS/JavaScript calculator. Open `index.html` in any modern browser to use it.

## Features

- **Arithmetic & controls:** `+`, `−`, `×`, `÷`, context-aware `%`, sign toggle (`±`), decimals, `AC`, backspace (`⌫`), and repeated `=`.
- **Precision & error handling:** Rounds binary floating-point artifacts (e.g. `0.1 + 0.2`), switches very large/small values to scientific notation, and handles division by zero cleanly.
- **Expression display & auto-scaling:** Displays the active operation above the result and scales font size for long numbers.
- **Keyboard support:** `0–9`, `.`, `+`, `-`, `*`, `/`, `%`, `Enter`/`=`, `Backspace`, and `Esc`/`c`.
- **History panel:** Collapsible calculation history persisted in `localStorage`; click any past result to reuse it.
- **Light & dark themes:** Respects `prefers-color-scheme` and remembers your toggle choice.
- **Accessible & safe:** ARIA labels, keyboard focus rings, responsive layout, and direct arithmetic logic (no `eval()`).

## Usage

Open `index.html` directly in your browser—no build step or server required.
