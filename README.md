# OriScript AI

**A dedicated AI-powered load script studio for Qlik Sense.**

Write, understand, troubleshoot and review Qlik load scripts without leaving your application. OriScript AI combines a structured script editor, an AI assistant, local quality checks, model data preview and reload controls in one independent visualization extension.

> **Version 2.5.5 — experimental community release** · Target: Qlik Sense Enterprise on Windows (August 2023). Local regression checks have passed, but live-server integration testing is still required.

![Dark editor with a retail load script](docs/images/01-editor-dark.png)

*Illustration of the v2.5.5 interface using synthetic retail data. All images below are illustrative UI mockups, not live Qlik screenshots. The AI settings and QA report are translated into English in the illustrations; the current extension displays these areas in Hebrew. The public build contains no organization-specific AI server address.*

## Contents

- [What you can do](#what-you-can-do)
- [Installation](#installation)
- [AI configuration](#ai-configuration)
- [Explore the editor](#explore-the-editor)
- [Safe workflow](#safe-workflow)
- [Troubleshooting](#troubleshooting)
- [Repository layout](#repository-layout)
- [Status and compatibility](#status-and-compatibility)

## What you can do

| Capability | How it helps |
| --- | --- |
| Script editor | Edit the real application load script with syntax highlighting, line numbering, local autocomplete, and undo/redo. |
| Section management | Navigate, add, rename and remove independent script sections. |
| Search | Find text in the current section or throughout the full script, with a count beside each section. |
| AI assistance | Ask questions, generate new code, repair selected code, or propose combined additions and replacements. |
| Review before applying | Inspect original and proposed code side by side before applying edits locally. |
| QA review | Detect possible script and data model issues using heuristic checks, with optional AI-assisted review. |
| Data preview | Browse loaded tables and fields without sending row values to the AI service. |
| Reload workflow | Save the script, start a reload, inspect the reload log and request cancellation when supported. |
| Themes | Switch between light and dark working environments. |

## Installation

1. Download `OriScriptAI-v2.5.5.zip` from the `release` directory.
2. In Qlik Management Console (QMC), open **Extensions > Import** and import the ZIP.
3. Open a duplicated, unpublished test application where you have edit and reload permissions.
4. Enter sheet edit mode, locate **OriScript AI** under Custom objects > Extensions, and add it.
5. Leave sheet edit mode and open the AI editor.

The extension ZIP contains the Qlik extension files at its root. The GitHub repository archive is not itself the QMC installer.

## AI configuration

| Setting | Example |
| --- | --- |
| Endpoint | `https://ai.example/v1/chat/completions` (replace with your approved endpoint) |
| Local Ollama | `http://127.0.0.1:11434/v1/chat/completions` |
| Model | The exact ID advertised by your AI service |
| JSON mode | Enable only for compatible structured-edit requests |
| Script context | Send only the code needed for the requested task |

The browser must be able to reach the endpoint and the gateway must allow the exact Qlik origin through appropriate CORS settings. On HTTPS pages, HTTP requests may be blocked by mixed-content and private-network restrictions. Prefer an authorized HTTPS gateway. Do not disable browser security protections.

The public source contains no organization-specific server origin. If an administrator has an approved internal HTTP hostname, it may be added to `approvedHttpOrigins` in a **private deployment copy** of `extension/core.js`. Do not commit private configuration, credentials, actual load scripts, reload logs or real data to GitHub. HTTP is unencrypted; use it only under an approved policy.

## Explore the editor

### 1. Navigate and search your script

Choose a section from the left panel. Each section displays its own line numbering, and the pencil button opens section management. Press **Ctrl+F** (or **Cmd+F** on macOS) to open Find. Search the current section or all sections, navigate between matches, and inspect the count beside each section. Counts disappear when Find is cleared or closed.

![Search for CustomerID across multiple script sections](docs/images/02-search.png)

*Illustrative example: searching for CustomerID finds two occurrences in the Sales section and two in Customers. The query highlights the corresponding identifiers in the editor.*

| Shortcut | Action |
| --- | --- |
| Ctrl/Cmd + F | Open Find |
| Enter / Shift + Enter | Next / previous search match in Find |
| F3 / Shift + F3 | Next / previous search match |
| Ctrl + Space | Local code completion |
| Ctrl/Cmd + Z | Undo |
| Ctrl + Y or Ctrl/Cmd + Shift + Z | Redo |
| Ctrl/Cmd + S | Save to Qlik |
| Ctrl/Cmd + C, X, V | Native copy, cut, paste |

### 2. Request and review an AI edit

1. Choose an approved AI endpoint and the exact model ID.
2. Select **Write / Fix / Optimize** and choose the edit scope.
3. Choose the script context to share; select code in the editor if using selection-only context.
4. Describe the change precisely. For example: “Round the Revenue calculation to two decimal places without changing the field name or source data.”
5. Click **Send to AI**. Review the Before and Proposed panes.
6. Click **Apply to editor** only if the result is correct, or discard the proposal.

![Side-by-side AI proposal in the light theme](docs/images/03-ai-proposal-light.png)

*Illustrative example: the original Revenue expression is compared with a proposed Round calculation. A proposal is not a saved script.*

| Edit scope | Expected result |
| --- | --- |
| Automatic | Propose changes and/or new code based on the request. |
| Replace existing code | Locate a unique existing block and propose its replacement. |
| Append new code | Add a complete new block at the end of the script. |
| Replace selection | Modify only the selected text. |
| Insert at cursor | Add code at the selected insertion point. |
| Combined | Support multiple targeted replacements plus new code. |
| Full rewrite | Replace the entire script; use sparingly and inspect carefully. |

Use **Ask / Explain** for questions without changing the script. JSON mode applies to compatible structured edit scopes; it is not needed for ordinary explanations. The model must return a valid proposal before the extension can apply an edit.

### 3. Inspect loaded data

After a successful reload, open **Data Preview** to select a table, inspect fields and view rows. The preview uses Qlik Engine responses and attempts alternate supported read modes if necessary. It reports missing or unverifiable values rather than manufacturing data. Preview rows represent the last successfully loaded model, not unsaved editor changes.

![Data Preview with seven rows of synthetic retail data](docs/images/04-data-preview.png)

*Illustrative example: inspecting the OrderID, CustomerID, ProductID, OrderDate, Quantity, UnitPrice and Revenue fields from a synthetic Sales table.*

### 4. Run a QA review

Choose **QA Scan** from the action menu or bottom panel. The local scan checks the script and available loaded-model metadata for patterns that may indicate problems, including duplicate table names or loads, disconnected tables, synthetic associations and loop risks. Findings include evidence and/or recommendations where available.

![Example of a QA finding for a disconnected table](docs/images/05-qa-review.png)

*Illustrative example: the synthetic Regions table has no shared fields with the other demo tables, so the review flags a possible disconnected-table issue. A disconnected table is not always a bug.*

Use **Review with AI** to prepare a separate review request. Choose the code context carefully; sharing the loaded model schema is optional and sends table and field names, not preview rows. The actual QA output is designed to be in Hebrew, except code and identifiers.

### 5. Save, reload and troubleshoot

- **Apply to editor** changes the local working copy only.
- **Save to Qlik** writes the script to the application and checks the result. It does not reload data.
- **Load** requests confirmation, saves the current script, and attempts a reload. After success, the editor opens Data Preview.
- **Reload Log** shows available progress and error details.
- **Stop Load** attempts same-session Engine cancellation when supported; an acknowledgment alone does not prove cancellation or rollback.
- **Export QVS** downloads a backup separately from Save.

## Safe workflow

1. Work in a duplicate test application; back up the original script.
2. Choose the AI request mode and context explicitly. Clicking Send to AI transmits the request and selected context to the configured service.
3. Review the proposed change before applying it to the editor.
4. Close the native editor before using Save to Qlik. Check the result by reopening the native editor.
5. Reload only when ready. Reload can modify data and write external files. Stop Load is best effort and cannot undo completed external writes.

QA findings are heuristic, not a guarantee of correct logic or a substitute for actual reload testing. Data preview depends on the engine's supported response modes. Do not provide secrets or sensitive scripts to unapproved AI services.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Extension is missing | Import the QMC installer (not the repository archive). Confirm the extension name and permissions, then refresh the browser. |
| Editor opens with an old version warning | Replace all extension files from the same release, then refresh the browser cache. Do not mix files from different versions. |
| AI endpoint rejected | Use an approved HTTPS endpoint or a permitted local endpoint. A private deployment may need its own authorized HTTP origin. |
| AI request fails | Check the exact endpoint path, model ID, network reachability, gateway, CORS and streaming compatibility. |
| Invalid proposal | Use a narrower target, include the needed context, or choose a model capable of structured edits. No invalid proposal is applied by design. |
| Data Preview unavailable | Confirm the last reload succeeded and refresh model metadata; supported preview response modes vary by engine. |
| Stop Load fails | Inspect the Reload Log for the Engine response. If necessary, use the supported native Qlik reload controls. Do not assume that cancellation reverses external writes. |
| Model or script changes unexpectedly | Review proposals and use a duplicated test application. Avoid concurrent edits in the native and AI editors. |

## Repository layout

- `extension/` — original AMD extension files, with the internal HTTP allowlist removed.
- `release/` — ready-to-import QMC ZIP.
- `CHANGELOG.md` — changes in 2.5.5.
- `docs/images/` — English-language illustrative UI examples.

To build an installation package, ZIP the contents of `extension/` (not the directory itself). No external JavaScript build step is required.

## Status and compatibility

Version 2.5.5 is based on 2.5.1. The original release passed 22 local mock-based regression tests. The publication copy changes only the internal HTTP allowlist in the runtime source. Syntax, the allowlist behavior, and archive contents were checked separately. Actual reload cancellation, data preview and installation still need verification against a live Qlik Sense server.

OriScript AI is an independent project and is not affiliated with or endorsed by Qlik.
