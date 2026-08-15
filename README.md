# Store Ready

Store Ready is a context-aware browser extension prototype that helps Petco store leaders act on important operational issues without creating another dashboard or report.

The extension stays quiet when no action is needed. When a supported report contains a critical issue, Store Ready presents a prioritized alert, points to the supporting data on the page, and gives the leader a ready-to-use recommendation.

## Hackathon MVP

- Recognizes the live Payroll Tracker only when Store 1162 is displayed.
- Ranks critical payroll, coverage, and local-impact alerts by priority.
- Guides the user directly to the numbers supporting an alert.
- Produces a changes-only schedule draft while preserving minimum coverage and partner availability.
- Demonstrates report-freshness checks for Sales Target and schedule recommendations in a controlled workspace.
- Remains silent on unsupported reports, hierarchy levels, and stores.

## Why it matters

Store leaders already move between several browser-based tools. Store Ready adds an intelligent action layer to those existing tools, reducing analysis time and helping leaders focus only on issues that require a decision.

## Technology

The MVP is a dependency-free Manifest V3 browser extension built with HTML, CSS, and JavaScript. It reads supported page content locally, applies deterministic demo rules, manages browser notifications and badges, and renders guided overlays without modifying production reports.

The production vision pairs the extension with Petco's upcoming Next.js platform and governed services for report metadata, business rules, location alerts, and schedule recommendations. That provides reusable integrations across Store Operations and other departments.

## Repository contents

- `store-ready-extension-0.5.1.zip` — loadable browser-extension prototype and source.
- `store-ready-demo-narrated.mp4` — narrated hackathon walkthrough.
- `DEMO_SCRIPT.md` — concise presentation script and walkthrough order.

## Run the prototype

1. Extract `store-ready-extension-0.5.1.zip`.
2. Open `edge://extensions` or `chrome://extensions`.
3. Enable **Developer mode**.
4. Select **Load unpacked** and choose the extracted extension folder.
5. Pin **Store Ready** to the browser toolbar.
6. Open the included demo workspace from the extension popup.

## MVP boundaries

Alert results and schedule recommendations are packaged hackathon fixtures. Page recognition, badges, overlays, guided reviews, open-tab detection, printing, copying, and email-draft actions are functional. The prototype never edits a production report or published schedule.

Team: **Shift Happens**

