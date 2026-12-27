# Design system

Read README.md for the rules. `tokens.json` is the source of truth.

- Never hard-code colors, fonts or spacing in a project; use `tokens.css` variables.
- To change a value, edit `tokens.json`, then update `tokens.css` to match.
- `components/*/preview.html` are the reference for each component.
- Add a component only after two projects need it.
