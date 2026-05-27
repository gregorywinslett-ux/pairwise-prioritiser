# Pairwise Prioritiser

A small browser-based prototype for turning group comparisons into visible criterion weights.

The app helps a facilitator:

- frame a decision question;
- enter 3 to 6 decision criteria;
- compare criteria pair by pair;
- review calculated criterion weights;
- optionally score options against the weighted criteria.

It is designed for low-risk small-group facilitation and early learning, not formal decision governance.

## Open the Prototype

Open `index.html` in a web browser.

No installation is required. The app is a single static HTML file with embedded CSS and JavaScript.

## Suggested Use

Use the prototype with fictional, low-risk, or sanitised examples first.

Good early test questions include:

- Which criteria should guide our next small project?
- Which workshop topics should we prioritise?
- Which improvement ideas should we discuss first?

## Important Cautions

This prototype is a facilitation aid. It makes group judgments easier to see and discuss, but it is not an objective decision engine.

The weighting method is approximate and facilitation-friendly. It is inspired by pairwise comparison approaches, but it is not a full formal AHP implementation.

Do not use the prototype as the only basis for high-stakes decisions.

## Privacy And Data

The app runs in the browser. It does not use a backend, database, login, analytics, or external API.

Information typed into the app is held in the browser during the session. If a user copies a summary or downloads an SVG, that exported file may contain whatever they typed.

For early testing, do not enter:

- personal information;
- confidential project details;
- staff or student names;
- sensitive organisational data;
- private commercial information.

## Known Limitations

- Sessions are not saved.
- There is no multi-user collaboration.
- There is no import or export of full app state.
- Browser clipboard permissions may affect copy buttons.
- Results should be reviewed through discussion before being treated as settled.

## Early Tester Questions

Ask testers:

- Was it clear what to do next?
- Did the comparison process make sense?
- Did the results feel explainable?
- Did anything feel misleading or overconfident?
- Would you use this in a small group?
- What would need to improve before wider sharing?

## Simple Deployment Route

The simplest deployment route is GitHub Pages.

Because this is a static HTML prototype, it can be hosted directly from a GitHub repository without a build step.
