# Learn_back

A collection of backend and full-stack learning projects. Each project folder is kept independent so its dependencies and setup can evolve without coupling unrelated exercises.

## Repository layout

- `back1/` — backend and frontend practice application
- `ecommerse/` — ecommerce learning project
- `hospital/` — hospital-management learning project
- Root-level JavaScript files — small backend and API exercises

> This repository is a learning workspace, not a single deployable application. Some folders may have their own package manifests and setup instructions.

## Working with a project

1. Open the project folder you want to work on.
2. Read its local README, if present.
3. Install dependencies inside that project's directory using its package manager.
4. Create a local `.env` file from the relevant example or setup notes.
5. Run that project's scripts from the directory containing its `package.json`.

For the original backend exercise:

```bash
cd back1/backend
npm install
npm start
```

If a frontend folder is present for the selected project, install and run it separately using its own package scripts.

## Repository hygiene

- Do not commit `node_modules/`, build output, logs, or local environment files.
- Keep each project's lockfile beside its package manifest.
- Add a project-level README when an exercise becomes independently runnable.
- Never commit database credentials, API keys, or production secrets.

## Status

This workspace is evolving as backend and full-stack concepts are practiced. Individual projects may be incomplete.
