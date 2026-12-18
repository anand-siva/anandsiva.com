# Preview changes to anandsiva.com

When Anand or GitHub user @drstangelog requests a change to this repository,
make the requested changes and follow these steps unless they ask otherwise.

1. **Work on `dev`.** Run `git status` and `git fetch origin`. Preserve unrelated
   work. Switch to `dev` and fast-forward it from `origin/dev` if available.
   If only the remote branch exists, run `git switch --track origin/dev`.
   If neither exists, run `git switch -c dev origin/main`.
2. **Make the changes.** If the Terminal theme is missing, run
   `git submodule update --init --recursive` from the repository root.
3. **Check the site locally.** Run `hugo server` from the repository root.
   Share the local URL Hugo prints (usually <http://localhost:1313/>).
   Open the affected pages, verify the requested changes, and fix any problems
   before pushing. Leave the server running for the requester to review.
4. **Push the preview.** Review the diff, stage only the requested files, and
   commit them. Confirm the current branch is `dev`, then run
   `git push -u origin dev`. Never force-push or push to production (`main`)
   as part of this workflow.
5. **Share the Cloudflare preview.** The push triggers Cloudflare Pages.
   In **Workers & Pages → anandsiva-com → Deployments**, find the `dev` build
   matching `git rev-parse HEAD`. Once it succeeds, check the affected pages
   and send the requester [the latest dev preview](https://dev.anandsiva-com.pages.dev/)
   with a short summary of the changes. Use **View build** to find the unique
   URL for that commit. If the build fails or you cannot verify it, report
   that clearly. The branch link may still show a previous build.
