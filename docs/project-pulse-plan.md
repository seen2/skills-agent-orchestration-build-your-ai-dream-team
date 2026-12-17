# Project Pulse implementation plan

## Summary and goal

Build a lightweight, polished static dashboard that lets Mona's contributors scan which projects are active, who owns them, each project's status, recent activity, priority or risk, and a short contributor-friendly summary. The page must render from `app/index.html`, load project records from `app/project-data.json`, and be previewable with the VS Code **Run Project Pulse Dashboard** configuration. This work also demonstrates the exercise's intended orchestration flow: the Orchestrator coordinates Designer and Coder rather than treating implementation as one undifferentiated task.

Keep the app static: no framework, build step, package installation, or unrelated files. The project brief requires a top-level `projects` array and, for each record, `name`, `owner`, `status`, `recentActivity`, and `priority`. Add a short `summary` to records to satisfy the contributor-friendly summary goal.

## Ordered phases and file assignments

### Phase 1 — Confirm the contract and design direction

- **Orchestrator:** Read `.github/project-pulse-brief.md` and this plan; set the scope, schema, CSS hook, launch, and validation contracts below.
- **Designer:** Define the visual direction and information hierarchy for the dashboard: readable project cards, clear status and priority treatment, accessible contrast, responsive spacing, and semantic/accessibility recommendations. Avoid editing Coder-owned files.
- **Coder:** Confirm the data and markup contract before implementation. Do not write files during this phase.
- **Files:** No new or changed files.
- **Dependency:** None; this phase establishes shared decisions before implementation.

### Phase 2 — Build independent data and style assets

- **Designer owns `app/styles.css`:** Implement the polished responsive dashboard styling. Include `.dashboard` and `.project-card` selectors, clear focus/contrast treatment, readable spacing, and card styling such as rounded corners and shadows. Style status and priority so meaning is not conveyed by color alone.
- **Coder owns `app/project-data.json`:** Create valid JSON with a top-level `projects` array and several realistic sample records. Each record must include `name`, `owner`, `status`, `recentActivity`, and `priority`, plus the short `summary`. Use consistent, human-readable status and priority values.
- **Files:** `app/styles.css`, `app/project-data.json`.
- **Dependency:** The shared interface contract from Phase 1. The files are independent once the required fields and CSS hooks are agreed.

### Phase 3 — Implement the page and runnable preview

- **Coder owns `app/index.html`:** Create the semantic page with the exact title **Project Pulse**, reference `styles.css`, load `project-data.json`, and render one visible `.project-card` per project. Show name, owner, status, recent activity, priority, and summary. Match the `.dashboard` and `.project-card` hooks agreed with Designer. Include loading, empty, and data-load error states; insert data as text rather than interpreting it as HTML.
- **Coder owns `.vscode/launch.json`:** Add strict JSON with no comments and a configuration named **Run Project Pulse Dashboard**. Run `python3 -m http.server 5500` with `cwd` set to `${workspaceFolder}/app`; use `serverReadyAction` to open `http://localhost:%s/index.html`, not the server root. Use a readiness pattern compatible with the Python server output.
- **Files:** `app/index.html`, `.vscode/launch.json`.
- **Dependencies:** Phase 2's CSS hooks and data schema. The launch configuration depends on the page path and server root being fixed as `app/`.

### Phase 4 — Integrate and validate

- **Orchestrator:** Review the integrated files against the brief and this plan, resolve any mismatch through the owner of the affected file, and report validation and remaining limitations.
- **Designer:** Check the rendered UI for visual hierarchy, responsive behavior, readability, and accessibility; request styling changes from the owner of `app/styles.css`.
- **Coder:** Run the file/data checks and preview the page through the launch configuration; fix implementation or configuration issues within the assigned files.
- **Files:** Existing files only: `app/index.html`, `app/styles.css`, `app/project-data.json`, `.vscode/launch.json`.
- **Dependency:** Phases 2 and 3 must be complete before integrated validation.

## Agent responsibilities

- **Orchestrator:** Coordinate phases, make file ownership and dependencies explicit, keep scopes non-overlapping, integrate the specialists' work, and summarize the result.
- **Designer:** Own `app/styles.css` and guide information hierarchy, card layout, responsive behavior, status/priority presentation, accessibility, contrast, and focus visibility. Report design tradeoffs and validation recommendations.
- **Coder:** Own `app/index.html`, `app/project-data.json`, and `.vscode/launch.json`; implement the agreed design and data contract, provide explicit loading/empty/error behavior, and validate the runnable static app. Do not edit Designer-owned CSS unless the Orchestrator explicitly reassigns that file.

## Dependencies and work scheduling

There are no third-party runtime or build dependencies. The preview requires Python 3 and a VS Code setup that supports the chosen launch configuration's server-ready browser action.

**Safe parallel work:** After Phase 1 establishes the required fields and CSS hooks, Designer can implement only `app/styles.css` while Coder creates only `app/project-data.json`. These tasks have separate files and known interfaces.

**Sequential work:** Phase 1 must precede implementation so the markup, schema, and style hooks agree. Coder should implement `app/index.html` and `.vscode/launch.json` after the Phase 2 contract/assets are settled. Integrated preview and validation must happen after all four app/launch files exist. Do not have Designer and Coder edit `app/styles.css` concurrently; do not make competing edits to any shared file.

## Edge cases and risks

- Missing, malformed, or unavailable JSON should produce a useful visible error rather than a blank dashboard; an empty `projects` array should have a clear empty state.
- Partial or blank record values should not break rendering or create confusing empty labels. Keep example data complete and use sensible display fallbacks if incomplete data is handled.
- Treat JSON values as text to avoid interpreting content as markup. Keep status and priority legible without relying only on color.
- A static page opened directly as a `file://` URL may not be able to fetch JSON. Use the launch configuration's local HTTP server.
- A port conflict or a Python server readiness-output variation could prevent automatic browser launch. Confirm the configured port and readiness pattern, and ensure the URL ends in `/index.html` so the server does not show a directory listing.
- The brief does not define project names, status vocabulary, or priority levels. Use a small, consistent illustrative set and avoid implying the sample data is authoritative.
- Test narrow viewports and keyboard navigation; long project names or activity text should wrap without breaking the card layout.

## Validation expectations

1. Parse `app/project-data.json` and confirm it has a top-level array named `projects`; check every record includes all five required fields and a contributor-friendly `summary`.
2. Confirm `app/index.html` has the exact title **Project Pulse**, links `styles.css`, loads `project-data.json`, and renders visible `.project-card` elements showing status, recent activity, priority, owner, name, and summary.
3. Confirm `app/styles.css` includes `.dashboard` and `.project-card`, polished card treatment, readable contrast, and responsive layout.
4. Parse `.vscode/launch.json` as strict JSON. Confirm the launch name is **Run Project Pulse Dashboard**, the server command is `python3 -m http.server 5500`, its working directory is `${workspaceFolder}/app`, and its browser URL opens `/index.html`.
5. Run **Run Project Pulse Dashboard** and verify the browser shows the dashboard, not a directory listing. Check normal, empty, and data-load failure behavior where practical; inspect keyboard focus and a narrow viewport.
6. Report checks actually performed and any environment-dependent checks not run. Do not stage, commit, or push.

## Open questions and working assumptions

- **Project records and exact labels:** The brief supplies no authoritative project list or enumerated status/priority values. Use concise illustrative records and consistent labels; replace them if Mona supplies approved data.
- **Summary field:** It is not among the five explicitly required fields, but the brief asks for contributor-friendly summaries. This plan assumes each record includes `summary`.
- **Browser and launch support:** The repository has no existing `launch.json` pattern or declared browser-debugging dependency. Follow the exercise's specified Python server and `serverReadyAction` URL, and verify in the target Codespace whether automatic browser opening is supported.
- **Failure-state presentation:** The brief does not prescribe exact copy or retry interaction. Provide concise, accessible feedback for empty and failed loads; keep the first implementation simple and dependency-free.
