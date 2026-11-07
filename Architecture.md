# Architecture

## Application structure

The site uses the Next.js App Router. `src/app/layout.tsx` provides the shared document layout, fonts, metadata, header, and footer. Route folders under `src/app/` define the pages.

The home, resume, and blog routes are implemented in `src/app/`. Shared header and footer components live in `src/components/`. Static assets are served from `public/`.

## Blog data flow

1. `src/lib/blog.ts` requests `posts.json` from the `master` branch of `ChenchuH/cdev2.0_blog_repo`.
2. The `/Blog` page calls `getPosts()` and renders each post as a link.
3. The `/Blog/[slug]` route checks the slug, finds its metadata in the post list, fetches the matching Markdown file, and renders it with `react-markdown`.
4. Blog data uses Next.js cache directives with a cache life measured in minutes.

The website code and blog post content are maintained in separate repositories.

## Rendering and styling

- Tailwind CSS 4 styles the pages.
- `react-markdown` renders Markdown post bodies.
- Next.js font loading uses Geist and Geist Mono.
- The root layout provides the shared page shell and metadata.

## Configuration

`next.config.ts` enables Cache Components, Partial Prefetching, the React Compiler, and the Tailwind Turbopack CSS loader. Package scripts are defined in `package.json`.