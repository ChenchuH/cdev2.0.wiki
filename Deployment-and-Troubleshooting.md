# Deployment and Troubleshooting

The project is a standard Next.js application. The public site is [chenchu.dev](https://chenchu.dev).

## Production build

To build and serve a production version locally:

```bash
npm run build
npm run start
```

The deployment host should install dependencies from `package-lock.json` and run the Next.js production build. The application fetches blog content from the public `cdev2.0_blog_repo` repository.

## Common issues

### Blog list fails to load

The blog index needs `posts.json` to be reachable from the configured raw GitHub URL. Check that the file exists on the `master` branch and contains valid JSON with a `posts` array.

### Blog post shows a 404

The post route returns not found if the slug is invalid, missing from `posts.json`, or its Markdown file cannot be retrieved. Check that the slug and `posts/<slug>.md` filename match.

### Post changes do not appear immediately

The app uses a minutes-based cache for blog data. Wait for it to refresh, then reload the page.

### Styles or fonts appear wrong

Check `src/app/globals.css`, the Tailwind CSS setup, and the font declarations in `src/app/layout.tsx`. If a build fails after a Next.js upgrade, consult the documentation for the installed Next.js version.

### Resume download is stale

Replace the PDF in `public/` and update any references in the resume page if the filename changes.