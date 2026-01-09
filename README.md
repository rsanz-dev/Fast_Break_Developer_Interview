# Sports Event Management

A full-stack sports event management application for creating, viewing, and managing sports events with venue information.

## Tech Stack

- Next.js 15+ (App Router)
- TypeScript
- Supabase (Database & Auth)
- Tailwind CSS
- shadcn/ui
- React Hook Form + Zod

## Features

- Email/Password and Google OAuth authentication
- Create, edit, and delete sports events
- Multiple venues per event
- Search by name, filter by sport type
- Responsive design

## Setup

### 1. Install Dependencies

```bash
npm install
```

### 2. Environment Variables

Create a `.env.local` file:

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
NEXT_PUBLIC_SITE_URL=http://localhost:3000
```

Get these from your Supabase project: **Settings** → **API**


### 5. Run

```bash
npm run dev
```

