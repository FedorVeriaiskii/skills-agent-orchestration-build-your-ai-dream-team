# Project Pulse Implementation Plan

## Summary

Build a small static Project Pulse dashboard that helps Mona's team quickly understand active projects, owners, statuses, recent activity, and priority levels. The implementation uses `app/index.html`, `app/styles.css`, `app/project-data.json`, and `.vscode/launch.json`.

The plan separates visual/accessibility decisions from implementation. Designer owns UI and styling guidance, while Coder owns HTML structure, data rendering, JSON, and launch configuration.

## Ordered Implementation Phases

### 1. Confirm the dashboard contract

- Review repository instructions and existing conventions.
- Confirm required fields, markup hooks, and launch behavior.
- Establish the data shape and page structure before implementation.

**Owner:** Orchestrator / Planner

### 2. Define the visual and accessibility direction

- Establish hierarchy: title, project summary, and project cards.
- Define status and priority treatments using text and color, not color alone.
- Include responsive behavior for desktop, tablet, and mobile widths.
- Define `.dashboard` and `.project-card` as deterministic CSS hooks.
- Recommend keyboard-readable markup and readable contrast.

**Owner:** Designer

**Files:** `app/styles.css`, advisory review of `app/index.html`

### 3. Create the project data

- Create `app/project-data.json` with a top-level `projects` array.
- Include `name`, `owner`, `status`, `recentActivity`, and `priority` for every project.
- Use representative contributor-friendly project entries.
- Ensure strict JSON syntax with no comments or trailing commas.

**Owner:** Coder

**File:** `app/project-data.json`

### 4. Implement the dashboard markup and data rendering

- Create `app/index.html` with the exact title `Project Pulse`.
- Link `styles.css` from the HTML.
- Reference or fetch `project-data.json`.
- Render one `.project-card` element per project.
- Show project name, owner, status, recent activity, and priority.
- Use semantic headings, lists, and labels where appropriate.
- Add a visible loading or data-error state if rendering is data-dependent.

**Owner:** Coder

**File:** `app/index.html`

### 5. Implement polished responsive styling

- Style the dashboard, header, project grid, cards, status badges, and priority treatment.
- Include `border-radius`, `box-shadow`, readable typography, and spacing.
- Use a responsive layout that handles one, two, and three-or-more columns.
- Preserve accessible text contrast and focus behavior.

**Owner:** Designer

**File:** `app/styles.css`

### 6. Create the VS Code launch configuration

- Create `.vscode/launch.json`.
- Add a configuration named `Run Project Pulse Dashboard`.
- Serve from `${workspaceFolder}/app`.
- Use `python3 -m http.server 5500`.
- Open `http://localhost:%s/index.html` through `serverReadyAction`.
- Ensure strict JSON with no comments.

**Owner:** Coder

**File:** `.vscode/launch.json`

### 7. Integrate and validate

- Verify HTML, CSS, JSON, and launch configuration agree.
- Confirm the page opens the dashboard rather than a directory listing.
- Review required hooks and responsive rendering.
- Document only remaining risks or open questions.

**Owner:** Orchestrator

## File Assignments

| File | Responsibility | Primary owner |
|---|---|---|
| `app/index.html` | Page title, semantic structure, stylesheet reference, JSON loading/reference, and project-card rendering | Coder |
| `app/styles.css` | Dashboard layout, card styling, badges, responsive behavior, accessibility, border radius, and shadows | Designer; Coder implements when assigned |
| `app/project-data.json` | Strict JSON project records containing all required fields | Coder |
| `.vscode/launch.json` | VS Code preview server and direct `index.html` browser launch | Coder |

## Designer and Coder Responsibilities

### Designer

- Guide layout and information hierarchy.
- Define project-card and status-badge presentation.
- Ensure priority and status remain understandable without relying only on color.
- Design responsive behavior and readable spacing.
- Provide validation expectations for visual and accessibility quality.
- Keep work within `app/styles.css` and advisory markup recommendations for `app/index.html`.

### Coder

- Implement `app/index.html`, `app/project-data.json`, and `.vscode/launch.json`.
- Apply approved styling decisions to `app/styles.css` when assigned.
- Preserve the exact required title and CSS/JSON hooks.
- Implement deterministic, explicit behavior.
- Validate JSON parsing and launch configuration syntax.
- Avoid changing files outside the assigned scope.

### Orchestrator

- Coordinate sequencing.
- Prevent overlapping file edits.
- Verify that all four files integrate correctly.
- Escalate blockers rather than hiding them.

## Dependencies

- `app/index.html` depends on final CSS classes in `app/styles.css`.
- `app/index.html` rendering depends on the `projects` shape in `app/project-data.json`.
- `.vscode/launch.json` depends on `app/index.html` existing at the app root.
- CSS implementation should follow the agreed markup hooks and card structure.
- JSON should be created before finalizing browser rendering logic.
- Launch configuration validation should occur after the app files exist.

## Parallel Work Decisions

### Can run in parallel

- Designer can define `app/styles.css` direction while Coder creates `app/project-data.json`.
- `.vscode/launch.json` can be prepared once the `app/` directory contract is confirmed.
- Visual review can begin once initial markup exists.

### Must run sequentially

- `app/index.html` project rendering should follow the confirmed JSON schema.
- Final styling should follow the implemented markup hooks.
- Final launch validation requires all app files to exist.
- Integrated validation must occur after HTML, CSS, JSON, and launch configuration are complete.

## Edge Cases to Handle

- JSON parsing failure or an unavailable fetch request.
- Empty `projects` array.
- Missing fields in a project record.
- Status or priority values that are unknown or unusually long.
- Long project names or owner names.
- Browser width too narrow for the project grid.
- Launch port `5500` already in use.
- Opening the server root instead of `app/index.html`.
- Disabled JavaScript or unavailable local JSON fetching.

## Validation Expectations

### Required content checks

- `app/index.html` contains `Project Pulse`.
- `app/index.html` links to `styles.css` and references or loads `project-data.json`.
- Project cards use the class `project-card`.
- Status, `recentActivity`, and priority are visible.
- `app/styles.css` contains `.dashboard` and `.project-card`.
- Styling includes `border-radius` and `box-shadow`.
- `app/project-data.json` is valid JSON and contains a top-level `projects` array.
- Every project includes `name`, `owner`, `status`, `recentActivity`, and `priority`.

### Launch checks

- `.vscode/launch.json` is strict JSON.
- It contains `Run Project Pulse Dashboard`.
- It uses `cwd: "${workspaceFolder}/app"`.
- It runs `python3 -m http.server 5500`.
- It opens `http://localhost:%s/index.html`.
- The launch opens the dashboard frontend, not a directory listing.

### Runtime checks

- Confirm multiple project cards render.
- Confirm no console or JSON parsing errors appear.
- Confirm cards remain readable at desktop and mobile widths.
- Confirm status and priority are understandable through both text and styling.
- Stop the preview server after verification.

## Open Questions

- How many project records should be included?
- Should status and priority use fixed allowed values or free-form text?
- Should the dashboard sort projects in JSON order or by priority?
- Is a summary count or project-count header required?
