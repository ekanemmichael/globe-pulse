# Pulse Earth

World news shown as signals on a rotating 3D globe. Headlines appear at the place they come from, then travel along arcs to a hub city.

Try the simulated version at [ekanem.online](https://ekanem.online/#work).

## How it works

1. **Ingest.** A Supabase edge function calls the [GNews](https://gnews.io) API for 6 of 43 countries per request, 1.2 seconds apart to stay inside the free tier's rate limit. The next request takes the next 6.
2. **Normalise.** Up to 8 headlines per country are spread across that country and its linked cities, with a small random offset so points don't overlap.
3. **Cache.** New headlines are merged with earlier ones in memory, deduplicated by ID and capped at the 200 newest. The cache is lost when the function restarts.
4. **Render.** The browser asks for new data every 60 seconds. Each headline gets an arc to the farthest of four hubs.

| Path | What it does |
|---|---|
| `supabase/functions/gnews-feed/index.ts` | Fetching, placing and caching headlines |
| `src/hooks/useGlobalEvents.ts` | Refreshing the data every 60 seconds |
| `src/components/PulseGlobe.tsx` | The globe, arcs and pulses |
| `src/components/ActivityFeed.tsx` | The list of headlines |

## Built with

TypeScript, React, react-globe.gl, Tailwind CSS, Vite and Supabase Edge Functions (Deno).

## Run it

```sh
npm install
npm run dev     # http://localhost:8080
```

The app reads these from `.env`:

```sh
VITE_SUPABASE_PROJECT_ID=
VITE_SUPABASE_PUBLISHABLE_KEY=
VITE_SUPABASE_URL=
```

To use your own Supabase project, add a GNews API key and deploy the function:

```sh
supabase secrets set GNEWS_API_KEY=your-key
supabase functions deploy gnews-feed
```
