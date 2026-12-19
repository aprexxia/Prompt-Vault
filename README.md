# PromptVault

A local-first AI prompt organizer for creators and developers. Save reusable prompts, personalize dynamic variables, and keep your library on your device — no account or backend required.

![PromptVault screenshot](./screenshots/promptvault-icon.svg)

> Add a screenshot of the app at `screenshots/promptvault-icon.svg` (or update the path above).

## Features

- **Local-first storage:** prompts persist in browser `localStorage`.
- **Search & filter:** search titles, prompt content, and tags; filter by category.
- **Dynamic variables:** write `{{variable}}` placeholders and fill them in a live prompt preview.
- **Prompt CRUD:** create, edit, and delete prompts.
- **Quick copy:** copy a saved prompt or a personalized final prompt.
- **Import & export:** back up and restore your library with JSON.
- **Responsive dark UI:** designed for desktop, tablet, and mobile, with a restrained charcoal-and-amber visual system.
- **Branded app icon:** custom SVG favicon and a compact vault logo mark.
- **Starter library:** six sample prompts across image, video, code, and writing.

## Tech stack

- React 18 + Vite
- Tailwind CSS 4 (with a small custom CSS layer for the visual system)
- Lucide React icons
- Browser `localStorage` and Clipboard APIs

## Getting started

### Requirements

- Node.js 18+ (recommended)
- npm

### Install and run

```bash
git clone https://github.com/YOUR_USERNAME/promptvault.git
cd promptvault
npm install
npm run dev
```

Open the local URL printed by Vite (usually `http://localhost:5173`).

### Production build

```bash
npm run build
npm run preview
```

The production bundle is generated in `dist/`.

## Dynamic variables

Add double-curly-brace placeholders anywhere in your prompt:

```text
Create a {{style}} illustration of {{subject}} using {{palette}} colors.
```

When the prompt is opened, PromptVault detects each unique variable and renders an input for it. The preview updates as you type.

## Data & privacy

All prompt data is stored in this browser's `localStorage`. There is no backend, account, analytics, or remote database. Clearing browser storage will remove the local vault, so export a JSON backup periodically. Imported JSON replaces the current vault.

## Project structure

```text
promptvault/
├── index.html
├── package.json
├── vite.config.js
├── README.md
└── src/
    ├── main.jsx
    └── style.css
```

## License

Choose a license before publishing (for example, MIT).
