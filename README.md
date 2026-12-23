# React todo app

A todo list with an About page, using React Router and Axios.

## Run it

Needs Node 24.15 or newer (22.22.2 or newer also works). The app is built with [Vite](https://vite.dev/).

```sh
npm ci
npm start          # development server at http://localhost:3000
npm test           # tests in watch mode; npm test -- --run runs them once
npm run build      # production build in build/
npx vite preview   # serve the build at http://localhost:4173/assessment---todo-app-part-1/
```

The todos come from the public `http://jsonplaceholder.typicode.com` fake API (answering as of December 2026). It accepts adds and deletes without saving them.

The production build is made for the `/assessment---todo-app-part-1/` sub-path from `homepage`, but the router has no matching `basename`, so neither page shows its content under that path. This was already true before the move to Vite. Use `npm start` to use the app.
