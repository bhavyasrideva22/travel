# Trip A Vista

This is a Vite + React + TypeScript travel web application featuring flights, hotels, packages, and a complete trip roadmap and ticketing flow.

## Tech Stack

- Vite
- React 18
- TypeScript
- Tailwind CSS
- shadcn/ui components
- React Router
- TanStack Query

## Getting Started

Prerequisites: Node.js (LTS) and npm or bun.

Install dependencies and start the dev server:

```sh
npm i
npm run dev
```

Build for production:

```sh
npm run build
npm run preview
```

## Project Structure

- `src/pages` – route pages (Home, Destinations, TripRoadmap, Payment, Ticket)
- `src/components` – UI components and sections
- `src/components/ui` – shadcn/ui primitives
- `public/` – static assets

## Features

- Advanced search with filters (destinations, dates, types, activities, price)
- Destinations list and cards
- Roadmap preview and full trip roadmap (before payment)
- Payment page
- Ticket page after payment with printable e-ticket

## License

MIT
