# TOCC v0.2 — demo development baseline

A browser-based, dark railway-inspired control centre. This release uses dependency-free HTML/CSS/JavaScript for the interface inside a minimal Next.js hosting scaffold. It is not yet a React/TypeScript implementation. The standalone `public/control.html` is also runnable directly in Edge/Chrome; browser storage support can vary on file URLs. For reliable local storage, use the HTTP development server.

## Windows / PowerShell

Extract the ZIP, open PowerShell in the `tocc-v0.2` folder (the one containing package.json), and run:

```powershell
node --version
npm --version
npm install
npm run dev
```

Node 20.9+ is required by the referenced Next.js setup; use a currently supported Node LTS. Open http://localhost:3000. For subsequent runs use `npm run dev`. To verify production locally, stop dev (Ctrl+C) and run `npm run build`, then `npm run start`.

Dependencies use npm's `latest` tags because package resolution is unavailable in the authoring environment. Review resolved versions, run `npm audit` and commit the generated package-lock.json after a successful install/build; use `npm ci` thereafter. The Next.js wrapper has not been built in the authoring environment.

## Included

- 13 standing services and six Class 9 services from TOCC-STD-001 v1.0; supporting 4Mxx/5Txx/6Rxx families.
- Control board, UK clock, search/filter, status editing, next actions, milestones, priority and restriction fields.
- Local browser persistence, editable daily WTT (rejects overlapping time slots), emergency status, manual capacity indication, generated briefing and reset.
- All default statuses and tasks are fictional. No outbound service calls or external dependencies in the control panel itself.

## Deployment boundary

Do not enter Network Rail work data, credentials, details of systems or recovery arrangements. No authentication or shared database is implemented. A hosted copy would expose the demo page publicly unless separately protected; localStorage is per browser/origin and does not sync across devices. A URL is not yet provisioned. For a demo-only URL, after a successful local build, push code to a new private repository and import into a permitted hosting project such as Vercel. Do not deploy real operational data to personal hosting. Confirm corporate policies, authorisation, access control, data classification and approved hosting before operational use. No corporate connectors are implemented. Next release: authenticated shared data store and React/TypeScript migration in approved environment.

## Verification performed

JavaScript syntax check passed. Chromium DOM tests using injected HTML and a mock localStorage passed: all 19 headcodes, search, edit and storage-write, WTT overlap rejection and add, Class 9 activation, briefing count, mobile page-width check. Direct file/HTTP navigation is blocked in the authoring browser, so real browser persistence on reload and the Next.js build remain unverified. No security audit or deployment has been performed.
