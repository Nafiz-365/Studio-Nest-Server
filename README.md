# StudioNest Server

<div align="center">

![Node.js](https://img.shields.io/badge/Node.js-20+-339933?logo=nodedotjs)
![Express](https://img.shields.io/badge/Express-4-000000?logo=express)
![MongoDB](https://img.shields.io/badge/MongoDB-6-47A248?logo=mongodb)
![License](https://img.shields.io/badge/license-ISC-blue)

**The authenticated REST API for the StudioNest creative workspace marketplace.**

[Frontend Repository](https://github.com/Nafiz-365/Studio-Nest-Client) ·
[Live Frontend](https://studio-nest-client.vercel.app/)

</div>

## Overview

StudioNest Server provides public studio discovery plus protected operations for
listing, booking, host management, and wishlists. It is an Express and MongoDB
service that verifies Better Auth JWTs issued by the companion Next.js frontend.

The API includes ownership enforcement, booking validation, overlap protection,
transactional host decisions, image validation, startup seeding, and MongoDB
index creation.

## Features

- Public studio directory, detail, and featured-studio endpoints
- Category, text, price, sorting, and pagination filters
- Protected studio creation, updates, and deletion
- Owner-only listing management
- Reservation validation with future-date and minimum-duration rules
- Transactional guest and studio capacity checks
- Double-booking prevention for pending and confirmed reservations
- Host confirmation or decline workflow
- User cancellation and booking-history endpoints
- Authenticated per-user wishlists
- Automatic demo data seeding and database index setup
- Remote JWKS JWT verification through Better Auth
- Local development authentication fallback behind an explicit environment flag

## Technology

| Area           | Technology                                    |
| -------------- | --------------------------------------------- |
| Runtime        | Node.js 20+                                   |
| Framework      | Express 4                                     |
| Database       | MongoDB                                       |
| MongoDB driver | `mongodb` 6                                   |
| Authentication | Better Auth JWT with `jose` JWKS verification |
| Configuration  | `dotenv`                                      |
| CORS           | `cors`                                        |
| Development    | `nodemon`                                     |

## Project Structure

```text
Studio-Nest-Server/
├── index.js        Express app, auth middleware, routes, and MongoDB logic
├── seedData.js     Initial studio catalog
├── .env.example    Documented environment template
├── package.json    Scripts and dependencies
└── README.md       Project documentation
```

## Getting Started

### Prerequisites

- Node.js 20 or newer
- npm
- MongoDB or MongoDB Atlas
- StudioNest frontend running at the configured `CLIENT_URL`

### Installation

From a PowerShell terminal:

```powershell
cd C:\Users\hp\Desktop\Studio-Nest-Server
npm install
Copy-Item .env.example .env
```

Configure `.env`:

```dotenv
PORT=8000
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/?retryWrites=true&w=majority
CLIENT_URL=http://localhost:3000
ALLOW_DEV_AUTH_FALLBACK=false
NODE_ENV=development
```

Start the API:

```powershell
npm run dev
```

The server is available at [http://localhost:8000](http://localhost:8000).

For production:

```powershell
npm start
```

## Environment Variables

| Variable                  | Required | Description                                           |
| ------------------------- | :------: | ----------------------------------------------------- |
| `PORT`                    |    No    | API port; defaults to `8000`                          |
| `MONGODB_URI`             |   Yes    | MongoDB connection string                             |
| `CLIENT_URL`              |   Yes    | Frontend origin used for CORS and JWKS lookup         |
| `ALLOW_DEV_AUTH_FALLBACK` |    No    | Enables the local-only demo fallback; default `false` |
| `NODE_ENV`                |    No    | Set to `development` or `production`                  |

Keep `ALLOW_DEV_AUTH_FALLBACK=false` outside local development. Never commit
`.env`, database credentials, or tokens.

## Authentication

Protected routes require:

```text
Authorization: Bearer <Better Auth JWT>
```

The server retrieves signing keys from:

```text
<CLIENT_URL>/api/auth/jwks
```

The JWT must contain a valid `email` claim. Ownership is then enforced against
studio and booking records rather than trusting user-supplied values.

In development only, `ALLOW_DEV_AUTH_FALLBACK=true` permits:

- `demo-token`, or
- a valid bearer token paired with `x-user-email`

The fallback is automatically unavailable when `NODE_ENV=production`.

## API Reference

### Health and Seeding

| Method | Endpoint        | Auth | Description                             |
| ------ | --------------- | :--: | --------------------------------------- |
| `GET`  | `/`             |  No  | API health information                  |
| `POST` | `/seed-studios` |  No  | Seed studios if the collection is empty |

### Studios

| Method   | Endpoint             | Auth | Description                                         |
| -------- | -------------------- | :--: | --------------------------------------------------- |
| `GET`    | `/studios`           |  No  | Browse, filter, sort, and paginate studios          |
| `GET`    | `/featured-studios`  |  No  | Return the top six featured studios                 |
| `GET`    | `/studio/:id`        |  No  | Fetch a studio by MongoDB `_id` or application `id` |
| `POST`   | `/add-studio`        | JWT  | Create a listing                                    |
| `PATCH`  | `/studio/:id`        | JWT  | Update fields owned by the authenticated host       |
| `DELETE` | `/studio/:id`        | JWT  | Delete a listing and cancel pending studio bookings |
| `GET`    | `/my-studios/:email` | JWT  | Fetch the authenticated host's listings             |

### Bookings

| Method   | Endpoint                     | Auth | Description                                |
| -------- | ---------------------------- | :--: | ------------------------------------------ |
| `POST`   | `/booking`                   | JWT  | Create a pending reservation               |
| `GET`    | `/my-bookings/:email`        | JWT  | Fetch the authenticated user's bookings    |
| `PATCH`  | `/booking/:id/cancel`        | JWT  | Cancel a pending booking owned by the user |
| `PATCH`  | `/booking/:id/host-decision` | JWT  | Confirm or decline a host-owned request    |
| `DELETE` | `/my-bookings/:id`           | JWT  | Permanently remove the user's booking      |
| `GET`    | `/host-bookings`             | JWT  | Fetch requests for the host's studios      |

### Wishlist

| Method | Endpoint           | Auth | Description                               |
| ------ | ------------------ | :--: | ----------------------------------------- |
| `GET`  | `/wishlist/:email` | JWT  | Fetch the authenticated user's studio IDs |
| `POST` | `/wishlist`        | JWT  | Add or remove a saved studio              |

## Studio Discovery

`GET /studios` supports:

| Parameter  | Example        | Description                                                            |
| ---------- | -------------- | ---------------------------------------------------------------------- |
| `category` | `Photo Studio` | Exact category; `All` returns all categories                           |
| `search`   | `podcast`      | Case-insensitive title, location, city, description, or amenity search |
| `minPrice` | `50`           | Minimum hourly rate                                                    |
| `maxPrice` | `250`          | Maximum hourly rate                                                    |
| `sort`     | `rating_desc`  | `price_asc`, `price_desc`, `rating_desc`, or `newest`                  |
| `page`     | `1`            | Page number; defaults to `1`                                           |
| `limit`    | `24`           | Page size; defaults to `24` and is capped at `100`                     |

Example:

```text
GET /studios?page=1&limit=24&category=Podcast%20Lounge&sort=rating_desc
```

Without `limit`, the endpoint returns a compatibility array. With `limit`, it
returns studios and pagination metadata:

```json
{
    "data": [],
    "pagination": {
        "page": 1,
        "limit": 24,
        "total": 0,
        "totalPages": 0
    }
}
```

## Booking Rules

- Date must use `YYYY-MM-DD`
- Time must use 24-hour `HH:MM`
- The booking date cannot be in the past
- Duration must be at least one hour
- Guest count must be at least one and may not exceed studio capacity
- Pending and confirmed bookings block overlapping time ranges
- Costs use hourly rate, an 8% service fee, and the studio deposit

The API creates bookings as `Pending`. Hosts can confirm or decline them.

## MongoDB

The database name is `studionest`. Collections are:

- `studios` - listing details, host ownership, images, and reviews
- `bookings` - reservation inputs, calculated costs, and status history
- `wishlists` - normalized email and saved studio IDs

Startup creates indexes for owner lookup, category/rate filtering, studio/date
booking queries, user history, and wishlist uniqueness. When the studios
collection is empty, the server seeds `seedData.js` automatically.

## Validation and Security

- JSON payload limit of `10mb`
- Remote JWT verification through Better Auth JWKS
- Owner checks for studio edits and deletions
- Restricted studio update fields
- Booking date, time, duration, guest, and capacity validation
- Atomic booking and host-decision transactions
- HTTP and HTTPS studio images only
- JPEG, PNG, and WebP data URL support with bounded payload size
- One to six images per listing
- Production responses hide internal error details

## NPM Scripts

```powershell
npm run dev  # Start with nodemon
npm start    # Start the API with Node.js
```

This repository does not currently define automated test or lint scripts.

## Deployment Checklist

1. Create an Atlas or hosted MongoDB database.
2. Set `MONGODB_URI` in the deployment environment.
3. Set `CLIENT_URL` to the deployed frontend origin.
4. Set `NODE_ENV=production`.
5. Leave `ALLOW_DEV_AUTH_FALLBACK=false`.
6. Configure the frontend `BETTER_AUTH_URL`, API proxy, and CORS origin.
7. Deploy with `npm start`.

## Related Repository

- Frontend: [StudioNest Client](https://github.com/Nafiz-365/Studio-Nest-Client)
