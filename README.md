# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

# Lovey   

Lovey is a small React application scaffolded with Vite. It demonstrates a minimal, fast development setup with HMR, ESLint, and a simple component structure.

Getting started

- Requirements: Node.js 16+ and npm (or yarn/pnpm)
- Install dependencies:

	npm install

- Run development server:

	npm run dev

- Build for production:

	npm run build

- Preview production build locally:

	npm run preview

Project structure (important files)

- `index.html` — app entry
- `src/main.jsx` — app bootstrap
- `src/App.jsx` — main app component
- `src/components/Top.jsx` — example component
- `src/counter.js` — simple counter logic
- `src/style.css`, `src/index.css` — styles
- `public/` — static assets

Notes

- This project uses Vite for fast builds and Hot Module Replacement.
- ESLint configuration is included; adjust rules in `eslint.config.js` if needed.

Contributing

- Open issues or pull requests and follow the existing code style.

License

- MIT
