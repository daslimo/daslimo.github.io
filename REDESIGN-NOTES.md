# Redesign — first implementation

Preserves the Jekyll architecture, Gemfile, lockfile, package.json, CNAME, collection content and existing primary permalinks. Adds /biography/ and /contact/. News and talks remain available in footer. Moves duplicate /markdown/ template into drafts. No new package dependencies.

## Preview before deployment
1. Back up your repository and create a new branch: `git switch -c redesign-preview`.
2. Copy the contents of this archive's website folder into the existing working tree (do not replace .git). Remove `_pages/markdown copy.md` from the working tree; its draft replacement is included.
3. Run `bundle install`, then `bundle exec jekyll serve` and visit the local URL printed by Jekyll.
4. Check desktop/mobile navigation, theme toggle, publication search, images, existing publication/project URLs and contact links.
5. Review `git diff`, update the archived résumé with a current version, and verify the full CV link before publishing.
6. Commit and push only after testing. Merge through your normal GitHub Pages workflow.

## Validation and limits
JavaScript syntax and changed YAML/front matter checked. Original collection records and dependency manifests byte-compared. Jekyll build and browser tests were not performed: required Jekyll gems are not installed in this environment. No live deployment. Dark theme overrides the existing light theme; legacy pages may require additional contrast adjustments. No Lighthouse or accessibility score is claimed. Existing sample pages other than the duplicate markdown template remain unchanged. The original biography is available in the original uploaded archive. Citation counts omitted pending verification. Existing résumé explicitly marked archived.
