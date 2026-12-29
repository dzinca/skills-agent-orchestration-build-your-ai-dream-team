# Project Pulse dashboard implementation plan

## Summary

Build Mona's lightweight, static Project Pulse dashboard for contributors. The page will summarize active projects, owners, status, recent activity, priority or risk, and a short contributor-friendly summary. It will use semantic HTML, responsive styling, and project data loaded from JSON over a local HTTP server. No application framework or package dependency is currently present or needed.

The repository brief is `.github/project-pulse-brief.md`. The implementation should preserve the existing `.vscode/tasks.json`; the launch configuration is the only VS Code file in scope.

## Agent responsibilities and file assignments

| Agent | Responsibility | Assigned files |
| --- | --- | --- |
| Orchestrator | Coordinate the phases, establish the shared HTML/CSS and data contracts before parallel implementation, keep file ownership separate, then integrate and verify the result. | No implementation files; reads and coordinates. |
| Planner | Identify requirements, dependencies, risks, and ownership boundaries; this plan is the implementation handoff. | `docs/project-pulse-plan.md` |
| Designer | Design the dashboard's information hierarchy, accessibility, responsive behavior, and polished card-based visual presentation. Implement styling against the agreed HTML class contract; include visible status badges, priority treatment, readable spacing, and the `.dashboard` and `.project-card` hooks. | `app/styles.css` |
| Coder | Implement semantic page structure and client-side rendering from the project data, provide representative project records, and add a deterministic VS Code launch configuration that serves the app directory and opens the page. Keep errors such as a failed data request or empty project list understandable. | `app/index.html`, `app/project-data.json`, `.vscode/launch.json` |

### File contracts

- `app/index.html` provides the page title and heading, semantic dashboard and project-card structure, accessible status/priority labels, and the small amount of browser-side code needed to load and render `project-data.json`.
- `app/styles.css` styles the agreed markup, including `.dashboard` and `.project-card`, with clear hierarchy, keyboard-visible focus where interactive elements exist, sufficient contrast, and a usable narrow-screen layout.
- `app/project-data.json` has a top-level `projects` array. Each project includes `name`, `owner`, `status`, `recentActivity`, and `priority`, plus a concise `summary` to meet the contributor-friendly summary requirement.
- `.vscode/launch.json` includes a **Run Project Pulse Dashboard** configuration. Its working directory is `${workspaceFolder}/app`; it starts a local static HTTP server rooted there and opens `index.html`, rather than opening a directory listing. Keep the file strict JSON and do not replace or modify `.vscode/tasks.json`.

## Ordered implementation phases and dependencies

1. **Confirm shared contracts and launch approach — Orchestrator.** Use the file contracts above to settle the element/class names, project fields, and local server behavior before implementation. Use the Codespace's existing VS Code JavaScript debugger and Python 3 built-in HTTP server if available; avoid adding dependencies.  
   **Dependency:** prerequisite for the parallel implementation phase.
2. **Implement dashboard files — Designer and Coder.** Once contracts are fixed, Designer implements the stylesheet while Coder implements the HTML/rendering, JSON data, and launch configuration. Both should stay within their assignments.  
   **Dependencies:** both depend on phase 1; Designer's CSS depends on the agreed class contract, and Coder's renderer depends on the agreed JSON shape. The four files have distinct owners, so these tasks can run in parallel.
3. **Integrate and validate — Orchestrator with Designer and Coder as needed.** Run the launch configuration, inspect the rendered page at desktop and narrow widths, and resolve integration issues with changes assigned to the responsible agent.  
   **Dependency:** phases 1 and 2 must be complete.

## Parallel work decisions

- **Can run in parallel:** after phase 1 locks the markup/class and data contracts, the Designer can style `app/styles.css` while the Coder builds `app/index.html`, `app/project-data.json`, and `.vscode/launch.json`. Their file assignments do not overlap.
- **Must run sequentially:** agree on contracts and confirm the launch mechanism before parallel work; integrate and validate only after both specialists finish. If implementation reveals a required contract change, pause the affected parallel work, update the contract, and coordinate the dependent file changes rather than letting agents independently redefine it.

## Validation expectations

- Parse `app/project-data.json` as JSON and verify the top-level `projects` array and required fields (`name`, `owner`, `status`, `recentActivity`, `priority`) for each record; verify each record also has a concise `summary`.
- Parse `.vscode/launch.json` as strict JSON. Confirm the named launch configuration uses `${workspaceFolder}/app`, serves that directory, and opens `/index.html`.
- In the Codespace, run **Run Project Pulse Dashboard** and verify that the browser shows the dashboard UI (not a directory listing), the JSON request succeeds, and project cards show the supplied data.
- Check the empty-project and failed-data-load states, and verify status and priority remain readable without relying on color alone.
- Inspect keyboard focus and semantic structure, text contrast, card spacing, and responsive layout at desktop and narrow viewport widths.
- Confirm `.vscode/tasks.json` and unrelated files remain unchanged; no package installation should be needed.

## Risks and open questions

- The project has no application code or package manifest yet, so the launch setup must be validated in the actual Codespace. If Python 3 or the built-in debugger configuration is unavailable, the Orchestrator should surface that constraint and agree on an alternative before expanding file scope or adding dependencies.
- Keep the dashboard static and local; do not introduce a backend, framework, or dependency unless a requirement discovered during implementation makes it necessary.
