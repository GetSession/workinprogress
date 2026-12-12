# workinprogress

## PR Titles

PR titles are Conventional Commits, because a squash merge makes the title the commit on `main`: `type(scope): subject`, e.g. `fix: show the right image on the landing page`. Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`. The scope is optional and names the area. The subject starts lowercase and has no trailing period. `.github/workflows/pr-title.yml` checks it.
