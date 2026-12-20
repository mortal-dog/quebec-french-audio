# Commit and push without asking

Owner 2026-11-07: "always auto commit and push for this repo also audio repo". When work here is
done, record it and push it with no picker: run `pnpm git:squash`. This repo keeps exactly one
commit (README.md says why), so never make a plain commit and push. Releases are driven from
`~/Repo/french`, whose `AGENTS.md` gives the order: the audio repos first, then the app.

## Skills

Read `~/Repo/script/instruction.md` for global conventions. Open shared skills
at `~/Repo/script/.github/skills/<name>/SKILL.md` and this repository's skills
under `.github/skills/<name>/SKILL.md` from its root.

## Manual deployment

The frozen audio contents stay pinned. Publish Pages only with an owner-approved manual dispatch
of `.github/workflows/pages.yml`. The owner approved a workflow-only normal commit on 2026-12-20
to disable deployment on push while preserving the existing history.
