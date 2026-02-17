# JavaScript Assignments — Repository Overview

This repository contains a series of JavaScript assignments organized by topic. Each assignment is provided as a standalone HTML file intended for inspection and execution in a web browser. The purpose of this README is to provide a concise, formal summary of the repository structure and basic instructions to run the examples locally.

## Repository structure

- `ASYNCHRONUS/` — Assignments demonstrating asynchronous JavaScript concepts (e.g., callbacks, promises, async/await).
  - `ASSIGNMENT_1.html`
  - `ASSIGNMENT_2.html`

- `DOM MANUPLATION/` — Assignments focused on Document Object Model manipulation and event handling.
  - `ASSIGNMENT_1.html`
  - `ASSIGNMENT_2.html`
  - `ASSIGNMENT_3.html`

- `ES6_Objects/` — Assignments illustrating ES6 object features and related language constructs.
  - `ASSIGNMENT_1.html`

## How to run

1. Open the desired `ASSIGNMENT_*.html` file directly in a modern web browser (Chrome, Firefox, Safari). Opening the file via the file system (`file://`) should be sufficient for most examples.

2. For assignments that load resources or require an HTTP context, serve the repository root with a minimal local server. For example, using Python 3 run from the repository root:

   python3 -m http.server 8000

   Then open `http://localhost:8000/` in your browser and navigate to the appropriate folder and file.

## Notes and assumptions

- The HTML files are expected to be self-contained demonstrations combining HTML, CSS and JavaScript. If any assignment depends on external assets or a specific server configuration, consult the individual file comments or the code within that file for additional instructions.
- This README is intentionally concise; for detailed commentary or changes, please update the relevant assignment file with inline documentation or add a dedicated markdown file within the corresponding folder.

## License and contribution

This repository does not include an explicit license file. If you intend to share or distribute this work, consider adding a `LICENSE` file. Contributions and clarifying edits to assignment descriptions are welcome via pull requests.

---

Generated: 17 February 2026
