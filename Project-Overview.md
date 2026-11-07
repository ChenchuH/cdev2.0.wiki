# Project Overview

`cdev2.0` is the Next.js application behind [chenchu.dev](https://chenchu.dev). It is a personal portfolio and blog with a home page, resume page, and Markdown blog posts served from a separate repository.

## Features

- Home page with a short profile and contact links
- Resume page with a downloadable PDF
- Blog index and individual post pages
- Responsive styling with Tailwind CSS
- Markdown rendering with React Markdown

## Main routes

| Route | Purpose |
| --- | --- |
| `/` | Home and contact links |
| `/Resume` | Resume page |
| `/Blog` | Blog post index |
| `/Blog/[slug]` | Individual blog post |

The route segments currently use uppercase `Resume` and `Blog`.

## Technology

- Next.js 16 App Router
- React 19
- TypeScript
- Tailwind CSS 4
- `react-markdown`

## Repository layout

```text
src/
├── app/                 # Route pages, layout, and global CSS
│   ├── Blog/            # Blog index and dynamic post route
│   └── Resume/          # Resume route
├── components/          # Shared header and footer
├── content/resume.md    # Resume source content
└── lib/blog.ts          # Fetches blog metadata and Markdown
public/                  # Resume PDF, icons, and static images
```