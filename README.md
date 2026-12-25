# Salesforce Challenge

Salesforce portal prototype built with React, TypeScript, and Vite.

Live demo: https://salesforce-challenge.vercel.app

## Tech stack

Declared in `package.json`:

- React 18 and React DOM
- TypeScript
- Vite
- React Router (`react-router-dom`)
- styled-components
- Material UI (`@mui/material`) with Emotion (`@emotion/react`, `@emotion/styled`)
- polished
- axios

Most layout and page styles use styled-components. The login page uses Material UI components. Login and contact forms submit with the Fetch API.

## Getting started

```bash
git clone https://github.com/rbll0/salesforce-challenge.git
cd salesforce-challenge
npm install
npm run dev
```

The development server is started by Vite (`npm run dev`).

Production build:

```bash
npm run build
```

`npm run build` runs `tsc` and then `vite build`. Preview the build with `npm run preview`. Lint with `npm run lint`.

## Pages

Routes are defined in `src/App.tsx`. Shared pages use a layout with a header, logo, main menu, and user menu.

### Home (`/`)

Landing page for Customer 360. The primary button navigates to `/contact`.

### Login (`/login`)

Form with corporate email and password fields. On submit, the page sends a POST request to `http://localhost:8000/login/autenticar` with `email_log` and `senha_log`.

### Contact (`/Contact`)

Lead form with name, corporate email, address, country/region, and comments. On submit, the page sends a POST request to `http://localhost:8000/clientes`.

The main menu links Produto, Industrias, and Aprendizado to `/`, and Contato to `/contact`. The user menu sends Login to `/login` and Cadastre-se to `/contact`.

Interface copy is in Portuguese.
