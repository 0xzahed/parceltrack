# ParcelTrack

One dashboard for courier parcels, made for Facebook sellers in Bangladesh who switch between several courier panels.

## Features

- Add a parcel by courier and tracking ID
- Statuses: pending, in transit, delivered, returned and cancelled
- Refresh the status of saved parcels
- Demo courier that works without any API key

## Getting started

You need Node.js 20.9 or newer.

```bash
git clone https://github.com/0xzahed/parceltrack.git
cd parceltrack
npm install
npm run dev
```

Open http://localhost:3000 and use the demo data button to fill the dashboard.

## Configuration

Everything is optional. To change a setting, create a `.env.local` file in the project root:

```bash
MONGODB_URI=mongodb://localhost:27017/parceltrack
STEADFAST_API_KEY=your_key
STEADFAST_SECRET_KEY=your_secret
```

Without `MONGODB_URI` the app keeps data in memory, so it resets when the server restarts.

## Courier support

| Courier | Status |
|---|---|
| Demo | Works without keys, returns sample statuses |
| Steadfast | Uses the Steadfast API, needs your merchant keys |
| RedX, Pathao | Not connected yet. Add the fetcher in `lib/couriers.ts` |

## API

| Route | Methods | Purpose |
|---|---|---|
| `/api/parcels` | GET, POST, DELETE | List, add and remove parcels |
| `/api/parcels/refresh` | POST | Fetch the latest status |
| `/api/parcels/seed` | POST | Add demo parcels |

## Project structure

```text
app/       dashboard page and API routes
lib/       business rules, storage and database connection
models/    Mongoose schemas
```

## Good to know

- There is no login yet. Add authentication before putting real customer data in it or hosting it publicly.

## Built with

Next.js 16, React 19, TypeScript, Tailwind CSS 4 and Mongoose.
