# Goal

A shared goal-tracking photo journal. No accounts, no sign-up — open and use. All data synced across everyone who opens the page.

## Architecture

| Layer | Tech | Purpose |
|-------|------|---------|
| Database | **Supabase** (PostgreSQL) | Project list, image metadata (shared) |
| Storage | **Cloudinary** | Image files (shared) |
| Frontend | Single HTML file | UI, no build step |

## Setup

### 1. Supabase (Database)

1. Create a free project at [supabase.com](https://supabase.com/) (500 MB database included)
2. Go to **SQL Editor** and run:

```sql
-- Create tables
create table nav_items (
  id uuid primary key default gen_random_uuid(),
  name text not null,
  order_num integer not null default 0,
  completed boolean not null default false,
  created_at timestamptz not null default now()
);

create table images (
  id uuid primary key default gen_random_uuid(),
  nav_id uuid not null references nav_items(id) on delete cascade,
  public_id text not null,
  thumbnail_url text not null,
  width integer,
  height integer,
  created_at timestamptz not null default now()
);

-- Enable RLS but allow public access (no auth needed)
alter table nav_items enable row level security;
alter table images enable row level security;

create policy "public_all" on nav_items for all using (true);
create policy "public_all" on images for all using (true);
```

3. Go to **Settings → API** — copy the **Project URL** and **anon public key**

### 2. Cloudinary (Image Storage)

1. Create a free account at [cloudinary.com](https://cloudinary.com/) (25 GB free)
2. Go to **Settings → Upload → Upload presets → Add upload preset**
3. Set **Signing Mode** to **Unsigned**, name it `goal_unsigned`
4. Copy your **Cloud Name** from the dashboard top-left

### 3. Configure the App

1. Open `index.html` in a browser
2. Click the ⚙️ icon in the top-left corner
3. Fill in all four fields and save

### 4. Share

Upload `index.html` to any static host (GitHub Pages, Netlify, Vercel, etc.) and share the URL. Everyone who visits sees the same projects and photos.
