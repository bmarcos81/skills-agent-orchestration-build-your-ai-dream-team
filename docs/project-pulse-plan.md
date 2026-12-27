# Project Pulse Implementation Plan

## Summary

Build a small static Project Pulse dashboard for Mona's team. The app will present project cards with names, owners, statuses, recent activity, priorities, and concise contributor context in a polished, accessible, responsive layout. The implementation will remain dependency-light: plain HTML, CSS, and JSON under `app/`, plus a VS Code launch configuration under `.vscode/`.

The Orchestrator will coordinate the work, the Planner has established this plan, the Designer owns the visual and accessibility direction, and the Coder owns the static implementation and launch setup.

## Ordered Implementation Steps

1. **Confirm the repository baseline and data contract**
   - Read `.github/project-pulse-brief.md`, the relevant agent definitions, and the repository's existing files.
   - Use `app/project-data.json` as the source of truth. The JSON must contain a top-level `projects` array.
   - Each project must include `name`, `owner`, `status`, `recentActivity`, and `priority`.
   - Do not introduce build dependencies or a framework for this static dashboard.

2. **Create realistic project data**
   - Assign `app/project-data.json` to the Coder.
   - Include enough representative projects to verify multiple status, priority, and ownership states.
   - Keep values deterministic and human-readable. Preserve exact field names and types expected by the HTML.

3. **Define the page structure and rendering behavior**
   - Assign `app/index.html` to the Coder.
   - Add the exact page title **Project Pulse**.
   - Link `styles.css` and load or reference `project-data.json`.
   - Provide a `.dashboard` container and generate visible elements with the `.project-card` class for each project.
   - Render project name, owner, status, recent activity, and priority. If a contributor-friendly `summary` field is added, expose it clearly rather than hiding useful context.
   - Add a semantic heading hierarchy, descriptive labels, and image-free markup that works without JavaScript frameworks.
   - If JavaScript fetches the JSON, handle fetch and JSON failures with a visible, useful error state instead of silently rendering an empty dashboard.

4. **Apply the polished visual design**
   - Assign `app/styles.css` to the Designer, with Coder integration allowed only after the HTML hook names are stable.
   - Include `.dashboard`, `.project-card`, `border-radius`, `box-shadow`, and responsive layout rules.
   - Use visible cards, status badges, clear priority treatment, readable spacing, consistent typography, and strong contrast.
   - Support narrow screens and avoid fixed widths that overflow on mobile.
   - Keep all interactive and status information distinguishable beyond color alone.

5. **Create the VS Code launch configuration**
   - Assign `.vscode/launch.json` to the Coder.
   - Create strict JSON with no comments.
   - Name the configuration exactly **Run Project Pulse Dashboard**.
   - Serve `app/` as the working directory with `python3 -m http.server 5500`.
   - Configure `serverReadyAction` to open `http://localhost:%s/index.html` externally, with a port pattern that matches the server's startup output.
   - Verify that the launch opens `index.html` rather than a directory listing.

6. **Integrate and validate the dashboard**
   - The Orchestrator verifies that HTML, CSS, JSON, and launch behavior agree.
   - Run local JSON and markup checks, start the configured server, and confirm the dashboard renders from `http://localhost:5500/index.html`.
   - Inspect desktop and narrow layouts, keyboard behavior, status/priority readability, and error states.
   - Make only the assigned files' integration corrections needed to close validation failures.

## Explicit File Assignments

| File | Primary owner | Responsibility |
|---|---|---|
| `app/index.html` | Coder | Page title, semantic structure, stylesheet/data references, project-card markup, and JSON rendering/error handling |
| `app/styles.css` | Designer | Dashboard and card styling, badges, typography, spacing, responsive behavior, contrast, and visual polish |
| `app/project-data.json` | Coder | Top-level `projects` array and representative project records |
| `.vscode/launch.json` | Coder | Deterministic VS Code launch configuration for the app and direct preview of `index.html` |

The HTML and CSS should share a small, documented class contract. Required hooks are `.dashboard` and `.project-card`; status and priority elements should use clear, consistent classes such as `.status-badge` and `.priority-badge` if implemented.

## Designer Responsibilities

- Establish the information hierarchy: project name and status first, owner and recent activity next, priority clearly visible.
- Create polished but restrained cards with consistent spacing, rounded corners, and shadows.
- Ensure status and priority are readable in the chosen palette and do not rely on color alone.
- Design for desktop and mobile widths and prevent cards or text from overflowing.
- Recommend semantic HTML and accessible labels rather than visual-only meaning.
- Keep styles deterministic and limited to `app/styles.css`.
- Report design decisions and validation risks to the Orchestrator.

## Coder Responsibilities

- Implement `app/index.html`, `app/project-data.json`, and `.vscode/launch.json` within the assigned scopes.
- Keep JavaScript simple and predictable; prefer clear rendering functions and explicit error messages.
- Use valid JSON and guard against missing or malformed project fields.
- Integrate the Designer's CSS hooks without changing design intent.
- Create launch JSON with the exact configuration name and server command.
- Run the smallest available checks and a browser preview before reporting completion.
- Do not alter files outside the explicit assignments.

## Dependencies

- `app/project-data.json` should be finalized before HTML rendering assumptions are integrated.
- `app/index.html` must define the DOM and CSS hook contract before `app/styles.css` can be finalized.
- `.vscode/launch.json` depends on `app/index.html` existing at the app root and on port `5500` being available.
- Final integration depends on all four files being present and internally consistent.
- The launch preview depends on no higher-priority process already occupying port `5500`.

## Parallel Work Decisions

- The Coder may draft the project-data shape and representative values while the Designer develops visual direction.
- Once the `name`, `owner`, `status`, `recentActivity`, and `priority` contract is stable, the Coder and Designer may work in parallel on `app/index.html` structure and `app/styles.css`, respectively.
- The Coder may prepare `.vscode/launch.json` in parallel with HTML/CSS work because it only depends on the app being under `app/`, not on the final card markup.
- Do not begin final responsive styling before the HTML exposes its final hook names.

## Sequential Work Decisions

- Planner research and requirements confirmation precede implementation.
- The project-data contract precedes populated HTML rendering.
- HTML structure and CSS hooks should precede final visual CSS polish.
- Launch configuration should be created only after the app entry point is confirmed.
- Final browser validation must follow integration of all app and launch files.

## Edge Cases

- Empty `projects` array: show an explicit “no projects” state rather than a blank dashboard.
- Missing or malformed JSON field: render a fallback label or an informative error without crashing.
- JSON fetch failure when opened through `file://`: launch and validate through HTTP, preferably the configured server.
- Unknown status or priority values: add fallback styling and readable text instead of assuming fixed enum strings.
- Long project names, owner names, or activity text: wrap text and preserve card layout.
- Narrow viewport: use one-column or fluid cards and avoid horizontal overflow.
- Port `5500` already in use: stop the conflicting process or revise the launch only if the expected port contract also changes.
- No JavaScript support or fetch restriction: the initial HTML can remain accessible, but project cards should ultimately come from the repository JSON in the intended HTTP preview.
- Status and priority values that differ only in color: include text badges and sufficient contrast.

## Validation Expectations

- `app/index.html` exists and contains the exact title `Project Pulse`.
- `app/index.html` links to `styles.css` and references or loads `project-data.json`.
- The dashboard renders project cards using the `.project-card` class.
- Project cards visibly show status, recent activity, and priority.
- `app/styles.css` contains `.dashboard` and `.project-card` and uses `border-radius`, `box-shadow`, and responsive rules.
- `app/project-data.json` parses as strict JSON, has a top-level `projects` array, and every project has `name`, `owner`, `status`, `recentActivity`, and `priority`.
- `.vscode/launch.json` is strict JSON with no comments and contains the exact name `Run Project Pulse Dashboard`.
- The launch configuration uses `${workspaceFolder}/app` semantics or an equivalent app-root working directory and `python3 -m http.server 5500`.
- `serverReadyAction` opens `http://localhost:%s/index.html`, and the browser shows the dashboard rather than a directory listing.
- Desktop and mobile layouts are readable; status and priority remain understandable without relying on color.
- JSON and HTTP load failures produce visible, intentional feedback rather than silent failures.

## Open Questions

- Should every project include a separate `summary` field, or should the dashboard derive contributor-friendly context from another existing field?
- What status and priority names should be standardized for badge styling and edge-case fallback behavior?
- Is live JSON fetching required, or may the Coder use static inline records that mirror the JSON file?
- Should project cards be purely informational, or are filters/sorting intended in this phase?
- Should status/priority colors include design-system values already used elsewhere in the repository, or may the dashboard establish a new local palette?
