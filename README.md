# Interactive Particle Canvas

A small React demo that fills the screen with falling snowflakes or rising balloons, with controls for particle size and density, a reset button and sound effects generated in the browser with the Web Audio API (no audio files).

**Status:** small prototype created in Google AI Studio and exported to GitHub. No tests.

## Tech stack

React 19 and TypeScript, Vite 6, Tailwind CSS 4, Motion (Framer Motion) for animation, Lucide icons, Web Audio API.

The project template from AI Studio also lists `@google/genai`, `express` and a `GEMINI_API_KEY` in `.env.example`, but the app does not call Gemini or use a server; none of them is needed to run it.

## Run locally

Requires Node.js 20 or newer.

```bash
npm install
npm run dev      # http://localhost:3000
```

`npm run lint` (TypeScript check) and `npm run build` both complete without errors.

## Deployed versions

AI Studio published builds at these addresses; they were not checked for this README and may require sign-in or no longer be online:

* [Production build](https://ais-pre-hw3qmmgspuht6jkk6ly4k5-819364098157.us-east1.run.app)
* [Development build](https://ais-dev-hw3qmmgspuht6jkk6ly4k5-819364098157.us-east1.run.app)
