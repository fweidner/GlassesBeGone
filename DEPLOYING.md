# Bringing the site live

This site is a static Astro build deployed to GitHub Pages via the workflow at
`.github/workflows/deploy.yml`. Follow these steps once to get it live; after that,
every push to `main` deploys automatically.

## 1. Create the GitHub repository

If you haven't already:

```sh
git init          # if this folder isn't a git repo yet
git add .
git commit -m "Initial site"
```

Then create a repo on GitHub (e.g. via the "New repository" button, name it
`GlassesBeGone` to match the default config) and push:

```sh
git remote add origin https://github.com/<your-username>/GlassesBeGone.git
git branch -M main
git push -u origin main
```

## 2. Point the site config at your repo

Open `astro.config.mjs` and replace the placeholders:

```js
export default defineConfig({
  site: 'https://<your-username>.github.io',
  base: '/GlassesBeGone', // match your repo name exactly (case-sensitive)
});
```

- If you're using a **custom domain** instead of `<username>.github.io/GlassesBeGone`,
  set `base: '/'` and add a `public/CNAME` file containing your domain — see step 5.
- Commit and push this change.

## 3. Turn on GitHub Pages for this repo

In the GitHub repo: **Settings → Pages → Build and deployment → Source**, select
**GitHub Actions** (not "Deploy from a branch"). That's the only setting needed —
the workflow file already does the rest.

## 4. Let the workflow deploy

Pushing to `main` triggers `.github/workflows/deploy.yml`, which builds the site and
publishes it to Pages. Watch it run under the repo's **Actions** tab. Once it finishes
(green check), the site is live at:

```
https://<your-username>.github.io/GlassesBeGone/
```

You can also trigger a rebuild manually at any time from **Actions → Build and Deploy →
Run workflow** — useful after adding a new entry without any other code changes.

## 5. (Optional) Custom domain

1. Add a `public/CNAME` file containing just your domain, e.g. `GlassesBeGone.com`.
2. In your DNS provider, add a `CNAME` record pointing your subdomain at
   `<your-username>.github.io` (or `A`/`ALIAS` records for an apex domain — see
   [GitHub's custom domain docs](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site)).
3. Set `base: '/'` in `astro.config.mjs` and update `site` to your custom domain.
4. In **Settings → Pages**, enter the custom domain and enable "Enforce HTTPS" once it's
   verified.

## Adding new entries after launch

Add a Markdown file to `src/content/bans/` (see the format described in `Readme.md`),
commit, and push to `main` — the site rebuilds and redeploys automatically. No extra
steps needed.

## Syncing bans from a private repo

`.github/workflows/sync-bans.yml` is a manual workflow that **moves** ban `.md` files from
a private GitHub repository into this one. In order, it:

1. copies the files into `src/content/bans/`,
2. sets "Last updated:" on the homepage (`src/pages/index.astro`) to today's date (UTC),
3. checks that the site still builds (so every entry passes the schema in
   `src/content/config.ts`),
4. opens a pull request,
5. deletes the synced files from the private repo, in one commit on the source branch.

It never pushes to `main` itself; merging the PR triggers the normal deploy. If any step
fails, the later steps don't run, so nothing is deleted from the private repo unless the
PR was opened.

### One-time setup

1. **Create a token for the private repo.** On GitHub: **Settings → Developer
   settings → Personal access tokens → Fine-grained tokens → Generate new token**.
   - Repository access: *Only select repositories* → pick the private bans repo.
   - Permissions: **Contents: Read and write** (needed to delete the moved files;
     *Read-only* is enough if you always run with `delete_from_source` off).
   - Give it an expiry date; you'll need to renew it.
2. **Store it as a secret in this repo:** **Settings → Secrets and variables → Actions →
   New repository secret**, name `BANS_REPO_TOKEN`, paste the token.
3. **Let Actions open PRs:** **Settings → Actions → General → Workflow permissions**,
   tick *Allow GitHub Actions to create and approve pull requests*.

If the source branch is protected against direct pushes, the delete step fails; the PR
is still opened, and you can delete the files by hand.

### Running it

**Actions → Sync bans from private repo → Run workflow**, then fill in:

| Input | Meaning | Default |
| --- | --- | --- |
| `source_repo` | Private repo, `owner/name` | — |
| `source_branch` | Branch to read from and delete from | `main` |
| `source_path` | Folder holding the `.md` files (top level only) | `bans` |
| `overwrite` | Replace files that already exist here with the private version | off |
| `delete_from_source` | Delete synced files from the private repo afterwards | on |

Files are matched by filename. A file is deleted from the private repo only when its
exact content is now in this repo: new files, files replaced with `overwrite` on, and
files that were already here unchanged. A file that differs from the copy here while
`overwrite` is off stays in the private repo (the run log shows a warning for it).
Other file types and subfolders are ignored and never deleted. If nothing changed, no PR
is opened and "Last updated" is left alone.

**After a run, the PR branch is the only copy of the new entries.** If you close the PR
without merging, keep its branch, or restore the files from the private repo's history
(the delete commit is titled "Remove N ban file(s) moved to …").

Note: the PR (title, body, commit message) names the source repo. If this repo is
public, that name becomes public too, and so does everything in the synced files —
check them for personal data (e.g. names of private individuals) before merging.
