# Contributing

## Change workflow

1. Create a branch for the change.
2. Make a focused edit in the relevant route, component, content, or configuration file.
3. Run the available checks:

   ```bash
   npm run lint
   npm run build
   ```

4. For UI changes, preview the site with `npm run dev` and check desktop and mobile layouts.
5. Open a pull request describing the change and any related updates to the blog content repository.

## Project-specific notes

- Keep blog post files and `posts.json` in sync in the separate blog repository.
- Preserve the existing uppercase `/Blog` and `/Resume` route segments unless intentionally changing links throughout the site.
- Avoid committing generated output or local environment files.
- Keep public assets in `public/` and reference them with root-relative URLs such as `/climbing.webp`.