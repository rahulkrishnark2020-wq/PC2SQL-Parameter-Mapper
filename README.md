# PC2SQL Parameter Mapper

Replaces `model_param('Param_X')` references in converted dbt SQL models with the real values from Informatica parameter files. Runs entirely in your browser: no server, no install, no API key, and nothing is uploaded anywhere.

## Use it

- **Locally:** download or clone this repo and open `index.html` in a browser.
- **On GitHub Pages:** in the repo go to **Settings → Pages**, choose the `main` branch and save. The tool is then available at `https://<your-username>.github.io/<repo-name>/`.

## How it works

1. Paste SQL or choose one or more `.sql` files.
2. Paste parameter files or choose one or more (`.par`, `.txt`, `.ini` or any plain-text file).
3. Optionally enter the Folder, Workflow and Session. If Session is blank it is read from the `-- session:` line in the SQL header.
4. Click **START MAPPING**, review each model, then copy or download the result.

Each model shows the parameters detected, mapped and unmapped, the mapped SQL (read-only, or editable on request), and a **VIEW MAPPING** panel with the original SQL and a summary table. **DOWNLOAD SQL** saves a `.sql` file and **DOWNLOAD ALL** saves a ZIP with the original file names and a `mapping_summary.txt`.

## Mapping rules

- Supported reference forms: `{{ model_param('X') }}`, `{{ model_param("X") }}`, and `model_param('X')` inside another Jinja expression (becomes a quoted string).
- Parameter files: `[Global]`, `[Folder.WF:workflow]`, `[Folder.WF:workflow.ST:session]` and `[Folder.Name]` sections (case-insensitive), `#` and `;` comments, blank lines, quoted or unquoted values, spaces around `=`, and `$` / `$$` name prefixes.
- Precedence: Session, then Workflow, then Folder, then Global. Duplicate definitions produce a warning and the later one wins.
- With no folder, workflow or session set, a parameter that exists only in scoped sections is used only if all definitions agree; otherwise it stays unmapped.
- Missing, empty or ambiguous parameters are never replaced. The original reference stays in the SQL and is listed in the warnings, and downloads ask for confirmation first.
- Option (on by default): replace direct `FROM schema.table` / `JOIN schema.table` references with import CTEs named after the table (`select *`, no filtering). Jinja `ref()`, `source()`, `config()`, `if/else`, comments and strings are not touched. Only the first table in a comma-separated `FROM` list is replaced.
- Your original files are never modified.

## Files

```
index.html       the application
local-shim.js    browser downloads and a small ZIP writer (no external libraries)
```
