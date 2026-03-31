# knip worktree repro

Minimal reproduction: knip reports false positive "unused files" in a **nested** git worktree.

## Setup

```bash
pnpm install
```

## Reproduce

```bash
# 1. From the main repo — knip reports no unused files
pnpm exec knip
# Exit 0 — clean

# 2. Create a nested worktree (inside the repo, path is gitignored)
mkdir -p .worktrees
git worktree add .worktrees/test -b test-branch

# 3. Install in the worktree
cd .worktrees/test
pnpm install

# 4. Run knip in the worktree — false positive unused files
pnpm exec knip
# Reports scripts/bootstrap.ts, packages/lib/src/bin.ts,
# packages/app/src/seed.ts, packages/app/src/migrate.ts as unused
# These are entry points discovered via package.json scripts/bin fields
# that knip correctly resolves in the main checkout but not the worktree
```

## Key details

- The worktree is **nested inside** the main repo (at `.worktrees/test`)
- The `.gitignore` contains `.worktrees/` to exclude worktree directories
- Entry points from `package.json` `bin` and `scripts` fields fail to resolve
- Entry points from `package.json` `main` and `exports` resolve correctly
- Same knip version, same config, same commit — different results
