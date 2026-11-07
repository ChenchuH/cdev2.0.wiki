# Getting Started

## Requirements

- Git
- Node.js and npm
- A network connection to fetch the remote blog content

## Install and run

```bash
git clone https://github.com/ChenchuH/cdev2.0.git
cd cdev2.0
npm install
npm run dev
```

Visit [http://localhost:3000](http://localhost:3000). The development server reloads as you edit files.

## Useful commands

| Command | What it does |
| --- | --- |
| `npm run dev` | Starts the Next.js development server |
| `npm run build` | Creates a production build |
| `npm run start` | Serves a production build locally |
| `npm run lint` | Runs ESLint |

To build and serve the production version locally:

```bash
npm run build
npm run start
```

## Where to make common changes

- Page content and route UI: `src/app/`
- Shared navigation and footer: `src/components/`
- Global styling: `src/app/globals.css`
- Blog fetching and caching: `src/lib/blog.ts`
- Resume source: `src/content/resume.md`
- Static images, icons, and resume PDF: `public/`