# Huzur Vakti

A Turkish-language web app that displays prayer times for a selected location and counts down to the next one.

**Status:** Web app · **Stack:** React · Vite · Tailwind CSS · Aladhan API

## What it does

- Supports Turkish province and district selection, international city selection and browser geolocation.
- Displays daily prayer times, a countdown, Hijri date information and a verse of the day.
- Uses virtualized lists to make location browsing easier.

## Getting started

```sh
npm ci
npm run dev
```

Open the Vite URL printed in the terminal and choose a location. Live data uses external services, including Aladhan for prayer times.

## Project structure

- [`src/App.jsx`](./src/App.jsx) coordinates location selection and the main dashboard.
- [`src/`](./src/) contains the interface and data-loading logic.

## Validation

Run `npm run lint` and `npm run build`.

## Scope and limitations

Calendar entries labeled for a specific year should be reviewed before using them for later years.

## License

See [LICENSE](./LICENSE).
