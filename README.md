# platform app template

A ready-to-deploy starter for [`tomkp/platform`](https://github.com/tomkp/platform).
A Go API + a static frontend that calls it — deployed to GCP on push.

## Use it

1. Click **Use this template** → create your repo (e.g. `tomkp/notes`).
2. Edit `api/main.go` and `web/index.html`.
3. `git push`.

Your app goes live at **`<repo-name>.tomkp.app`** — TLS, a preview environment
on every PR, and teardown when the PR closes. No configuration: the deploy
account, region, and domain come from the platform repo, and the app name is the
repo name.

## Layout

```
api/main.go     Go API — serves /api/hello (the frontend calls it same-origin)
web/index.html  static frontend (no build step)
deploy.yaml     optional — only declares the static web; delete for API-only
.github/workflows/deploy.yml   calls the reusable platform workflow
```

## Add a Postgres database

Drop SQL files in `api/migrations/` and give the API a `migrate` subcommand
(embed the files and apply them), then add to `deploy.yaml`:

```yaml
database:
  migrations:
    runner: command
    command: ["/cnb/lifecycle/launcher", "main", "migrate"]
```

The platform provisions a per-app database on the shared instance, injects
`DATABASE_URL`, and runs the migration job before the new revision serves.

## Local run

```sh
cd api && go run .     # http://localhost:8080/api/hello
```
