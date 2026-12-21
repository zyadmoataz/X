# X — a Twitter/X clone built with Next.js 15

A working clone of the X (Twitter) interface: home feed, post composer, replies, likes, reposts, bookmarks, profiles with followers/following, notifications, messages, explore and search. Built to practise a Next.js App Router app with real authentication, a hosted Postgres database and cloud media uploads.

There is no public deployment right now, so run it locally.

## What's in it

- **Auth:** Supabase email/password auth with the session handled in `src/context/AuthContext.tsx` and protected routes in `src/middleware.ts`.
- **Data:** posts, users and notifications through `src/services/post.service.ts`, `user.service.ts` and `notification.service.ts`, plus server actions in `src/actions/`, typed against `src/types/supabase.ts`.
- **Media:** image upload, cropping and delivery through ImageKit (`src/components/Image.tsx`, `src/components/ImageEditor.tsx`).
- **UI:** parallel route for the compose modal (`src/app/@modal/compose/post`), a three-column responsive shell (`src/components/LeftBar.tsx`, `RightBar.tsx`), dark theme, Tailwind.

## Stack

Next.js 15 · React 19 · TypeScript · Tailwind CSS · Supabase (auth + Postgres) · ImageKit · date-fns

## Run it locally

```bash
npm install
npm run dev
```

Add `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` and the ImageKit public/private keys to `.env.local`. You also need a Supabase project with the tables the services query (`posts`, `users`, `comments`, `likes`, `bookmarks`, `notifications`), see `src/services/`.

## Status

A practice clone, not a product. `src/lib/mockData.ts` holds sample data for parts of the UI.
