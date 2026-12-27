# Project Pulse implementation plan

## Goal

Build a lightweight static Project Pulse dashboard that lets Mona's contributors
quickly see active projects, owners, current status, recent activity, priority or
risk, and a short contributor-friendly summary. The page should be polished,
accessible, responsive, and runnable through the VS Code **Run Project Pulse
Dashboard** configuration.

## Responsibilities

- **Orchestrator:** Use this plan to coordinate the specialists, keep their file
  scopes distinct, verify the integrated dashboard, and report any limitations.
- **Planner:** Establish the file ownership, dependencies, sequencing, and
  validation described here; flag uncertainties before implementation.
- **Designer:** Define the page hierarchy, card layout, typography, spacing,
  status and priority treatments, responsive behavior, and accessible color and
  focus states. Own `app/styles.css` and agree on its class hooks with Coder.
- **Coder:** Own `app/index.html`, `app/project-data.json`, and
  `.vscode/launch.json`. Implement accessible markup and rendering, provide
  project data that follows the shared schema, and configure the local preview.
  Keep the HTML hooks aligned with Designer's CSS contract.

## Ordered phases and file assignments

### 1. Confirm the shared UI and data contracts

- Orchestrator confirms this brief and plan with Designer and Coder.
- Designer specifies the dashboard hierarchy and CSS hooks, including
  `.dashboard` and `.project-card`, status/priority badge hooks, and responsive
  behavior.
- Coder confirms the data fields and HTML rendering approach before building.
- No implementation files need to be created in this phase.

### 2. Produce independent design, data, and preview foundations

Once the shared contracts are agreed, these assignments can proceed in
parallel:

- **Designer — `app/styles.css`:** Implement the polished, responsive visual
  system and the agreed selectors. Include readable contrast, spacing, rounded
  cards, subtle shadows, visible keyboard focus, and status/priority styles.
- **Coder — `app/project-data.json`:** Create valid JSON with a top-level
  `projects` array. Each project must include `name`, `owner`, `status`,
  `recentActivity`, and `priority`; include a short `summary` so the requested
  contributor-friendly context is visible. Use a few realistic, clearly
  distinguishable sample projects.
- **Coder — `.vscode/launch.json`:** Create strict JSON with a configuration
  named **Run Project Pulse Dashboard**. Serve the `app/` directory, set
  `cwd` to `${workspaceFolder}/app`, run `python3 -m http.server 5500`, and
  configure `serverReadyAction` to open
  `http://localhost:%s/index.html` once the server is ready. This ensures the
  browser opens the dashboard rather than a directory listing.

### 3. Build the page against the agreed contracts

- **Coder — `app/index.html`:** Add the exact page title **Project Pulse**,
  reference `styles.css`, and load `project-data.json`. Render one visible
  `.project-card` for each record, displaying its name, owner, status,
  `recentActivity`, priority, and summary. Use semantic landmarks and headings,
  accessible labels, and text that remains understandable without color.
- Keep the data-loading/rendering script in `index.html` unless the Orchestrator
  explicitly expands scope; the four planned deliverables do not include a
  separate JavaScript file.
- Handle loading, empty-project, and fetch-error states. Build DOM content
  safely (for example, insert data as text rather than interpreting it as
  markup).

### 4. Integrate and validate

- Orchestrator checks that HTML class hooks agree with Designer's CSS and that
  rendered fields match the JSON schema.
- Coder and Designer resolve integration issues only in their assigned files;
  coordinate any necessary shared-contract change before editing across scopes.
- Run the launch configuration and inspect the actual browser view before
  handing off.

## Dependencies and work scheduling

- The schema and visual/class-hook contract should be agreed in Phase 1. This is
  the prerequisite for parallel implementation without markup/CSS drift.
- After that agreement, Designer can implement `app/styles.css` independently
  while Coder prepares `app/project-data.json` and `.vscode/launch.json`.
- These three Phase 2 files have distinct owners and no direct file overlap.
- Coder's `app/index.html` work follows the contract and can start alongside
  Phase 2 if the class hooks and schema are explicitly fixed; otherwise keep it
  sequential until those decisions are supplied. Integration follows all four
  files.
- Browser verification must follow creation of the page, data, styles, and
  launch configuration. Do not treat successful JSON parsing or a ready server
  alone as proof that the dashboard renders correctly.

## Validation expectations

1. Parse both JSON files:
   - `python3 -m json.tool app/project-data.json`
   - `python3 -m json.tool .vscode/launch.json`
2. Inspect the implementation for the exact **Project Pulse** title, CSS and
   JSON references, `.dashboard` and `.project-card` hooks, and rendering of all
   required project fields including summary.
3. Check that the data has a top-level `projects` array and every record has
   `name`, `owner`, `status`, `recentActivity`, and `priority`.
4. Check the launch configuration's name, app working directory, server command,
   and URL target. Run **Run Project Pulse Dashboard** and verify that it opens
   `index.html`, displays cards rather than a directory listing, and serves the
   JSON successfully.
5. In the browser, check the desktop and narrow/mobile layouts, visible status
   and priority text, keyboard focus, and loading/empty/error behavior.
6. Run `bash scripts/validate-exercise.sh` when the repository environment and
   exercise prerequisites are available; investigate any failure specific to
   the generated learner files.

## Assumptions and blockers

- The dashboard is a small static app with no build system or new dependencies;
  Python 3 is available in the Codespace for local preview.
- The required JSON fields are mandatory; `summary` is an additional field to
  satisfy the brief's contributor-friendly-summary requirement.
- Fetching the JSON requires serving the app over HTTP. Opening `index.html`
  directly with `file://` is not a supported validation path.
- The repository does not currently contain the `app/` directory or the planned
  learner output files. This is expected before implementation, not a blocker.
- Confirm that the VS Code environment supports the chosen launch/debug type
  and browser-opening action. If it does not, Coder should select the closest
  built-in launch type that preserves the required command, `app/` working
  directory, and `index.html` URL.
