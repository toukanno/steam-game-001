# CLAUDE.md — AI Assistant Guide for steam-game-001

## Project Overview

**steam-game-001** is a Steam game project built with **Vite + React** and deployed to **Vercel**.

## Tech Stack

- **Framework:** React 19 with Vite 8
- **Language:** JavaScript (JSX)
- **Linting:** ESLint 9 with React Hooks and React Refresh plugins
- **Deployment:** Vercel
- **Package Manager:** npm

## Repository Structure

```
steam-game-001/
├── public/              # Static assets served as-is
├── src/
│   ├── assets/          # Importable assets (images, etc.)
│   ├── App.jsx          # Root application component
│   ├── App.css          # App-level styles
│   ├── main.jsx         # Entry point — mounts React app
│   └── index.css        # Global styles
├── index.html           # HTML entry point (Vite uses this)
├── package.json         # Dependencies and scripts
├── vite.config.js       # Vite configuration
├── eslint.config.js     # ESLint flat config
├── vercel.json          # Vercel deployment settings
├── CLAUDE.md            # This file
└── README.md            # Project description
```

## Development Commands

```bash
npm install          # Install dependencies
npm run dev          # Start dev server (http://localhost:5173)
npm run build        # Production build → dist/
npm run preview      # Preview production build locally
npm run lint         # Run ESLint
```

## Deployment

- **Platform:** Vercel
- **Build command:** `npm run build`
- **Output directory:** `dist`
- SPA routing is configured via `vercel.json` rewrites

## Code Conventions

- **Components:** PascalCase `.jsx` files (e.g., `App.jsx`)
- **Styles:** CSS files co-located with components
- **ESLint:** Flat config format (`eslint.config.js`)
- Run `npm run lint` before committing

## Git Workflow

- **Primary branch:** `main`
- **Commit signing:** Enabled (SSH signatures)
- Write clear, descriptive commit messages
- Keep commits focused on a single change

## Key Reminders for AI Assistants

- Read existing files before modifying them
- Run `npm run build` to verify changes compile correctly
- Run `npm run lint` to check for lint errors
- Keep changes minimal and focused on what was requested
- Update this CLAUDE.md when significant project infrastructure changes
