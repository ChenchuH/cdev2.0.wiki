# Blog Content

Blog posts are stored in the separate [cdev2.0_blog_repo](https://github.com/ChenchuH/cdev2.0_blog_repo). The website reads from the `master` branch using GitHub Raw URLs.

## Expected content format

The content repository should provide:

```text
posts.json
posts/<slug>.md
```

`posts.json` has a top-level `posts` array. Each item contains:

```json
{
  "slug": "example-post",
  "title": "Example Post",
  "date": "2026-11-07",
  "description": "A short summary of the post."
}
```

Use lowercase letters and numbers separated by single hyphens for the slug, such as `my-first-post`. The Markdown filename must match it: `posts/my-first-post.md`.

## Add or edit a post

1. Create or edit the Markdown file under `posts/` in the blog content repository.
2. Add or update its entry in `posts.json`.
3. Make sure the slug matches in the JSON entry and filename.
4. Commit the content to the `master` branch.
5. Visit `/Blog` and open `/Blog/<slug>` to check the post.

The website caches blog data for a period measured in minutes, so changes may not appear immediately.

## Troubleshooting

- **Post missing from the index:** Check that the JSON is valid and that the entry is in the `posts` array on `master`.
- **Post link returns 404:** Check that `posts/<slug>.md` exists and that its slug matches the JSON entry.
- **Post does not update immediately:** Allow the minutes-based cache to refresh, then reload.
- **Blog fails to load:** Check that the raw GitHub URLs for `posts.json` and the Markdown file work.