# NoteHub (Next.js)

The NoteHub notes app moved to Next.js with the App Router.

**Live demo:** [06-notehub-nextjs-five-jade.vercel.app](https://06-notehub-nextjs-five-jade.vercel.app/)

## Features

- Home page and notes page with search, pagination, create and delete
- Note details page `/notes/[id]`
- Data is prefetched on the server and passed to the client with `HydrationBoundary`
- Loading and error pages

## Tech stack

Next.js (App Router), TypeScript, TanStack Query, Axios, Formik, Yup, CSS Modules

## Getting started

```bash
git clone https://github.com/kskarina/06-notehub-nextjs.git
cd 06-notehub-nextjs
npm install
```

Create a `.env.local` file in the project root:

```text
NEXT_PUBLIC_NOTEHUB_TOKEN=your_notehub_token
```

Then run `npm run dev` and open [http://localhost:3000](http://localhost:3000).

## Author

Karina Strupinska – [GitHub](https://github.com/kskarina) · [LinkedIn](https://www.linkedin.com/in/karina-strupinska/)
