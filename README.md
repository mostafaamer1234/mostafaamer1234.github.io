# mostafaamer1234.github.io

My portfolio: **https://mostafaamer1234.github.io**

Every project runs live inside a window in the middle of the page, so you can use each app without leaving the site. Pick a project from the strip above the window, or use the arrow keys.

[![The portfolio switching between live projects](assets/portfolio.gif)](https://mostafaamer1234.github.io)

## How it works

- One static page (`index.html`) with no build step, served by GitHub Pages.
- Each project is a deployed app loaded in an `iframe`. An app loads the first time you open it, and the last four stay alive so switching back keeps their state.
- Links like `#jayd` or `#advisor` open a specific project.
- `robot.html` is an interactive results page for [robot-policy-evals](https://github.com/mostafaamer1234/robot-policy-evals), which has no hosted app of its own.

## Run locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.
