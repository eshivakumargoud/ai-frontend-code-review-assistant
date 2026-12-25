# PixelCheck — Frontend Code Review Assistant

A browser-based HTML review prototype that flags a small set of common accessibility and maintainability issues using transparent local rules.

> Portfolio project built with React, TypeScript, and Vite. This repository is a frontend prototype; see **Limitations** before describing its capabilities.

## Features

- Editable HTML sample editor
- Local checks for missing image alt text, clickable divs, inline heading styles, hard-coded colors, and viewport metadata
- Findings grouped by severity with line references
- Actionable recommendations for selected findings
- Copyable review report
- Responsive desktop, tablet, and mobile preview placeholder controls

## Tech stack

- React
- TypeScript
- Vite
- Lucide React icons
- CSS

## Getting started

### Prerequisites

- Node.js 18+
- npm

### Install and run

```bash
npm install
npm run dev
```

Open the local URL printed by Vite.

### Production build

```bash
npm run build
npm run preview
```

## Project structure

```text
src/
  App.tsx       # Main application and interactions
  main.tsx      # React entry point
  style.css     # Responsive application styling
index.html      # Vite HTML entry point
vite.config.ts
tsconfig*.json
```

## Limitations

- Checks use simple regular expressions and are not a complete HTML parser or compiler.
- The tool is not a full security scanner or accessibility audit.
- The score is heuristic and is not a standards-compliance score.
- The preview panel is a placeholder, not a live browser rendering.

## Roadmap

- [ ] Use an HTML AST parser for robust analysis
- [ ] Integrate axe-core for accessibility checks
- [ ] Add a sandboxed live preview
- [ ] Add unit tests for each rule
- [ ] Add optional AI review through a secure backend

## Security and privacy

- Do not commit API keys, access tokens, passwords, or private user data.
- Keep future third-party API credentials on a backend; do not expose secrets in browser code.
- Use least-privilege permissions for any future workspace integrations.

## License

MIT. See [LICENSE](LICENSE).

## Portfolio note

This project demonstrates frontend implementation and workflow design. Be transparent about which features are implemented locally and which integrations remain future work.
