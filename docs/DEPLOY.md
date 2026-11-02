# Deploying

Production deploys run from GitHub Actions and only when started by hand. Pushing to `main` runs CI but never deploys. Any machine signed in to GitHub can deploy; it needs no Cloudflare login or local secrets.

```sh
gh workflow run deploy.yml                          # Deploy main
gh workflow run deploy.yml -f dry_run=true          # Show live state and pending migrations; change nothing
gh workflow run deploy.yml -f migrate=true          # Migrate the live and test databases, then deploy
gh workflow run deploy.yml -f register_commands=true    # Deploy, then update slash commands
gh workflow run deploy.yml -f sync_discord_token=true   # Deploy, then copy DISCORD_TOKEN to Cloudflare
```

The same options are available under **Actions > Deploy > Run workflow**. The workflow only runs from `main` and runs `npm run check` before changing anything.

There is no staging environment. `#games` and the private test channel share one Worker, so a deploy is live for both immediately.

## Secrets

Both are stored as GitHub repository secrets. GitHub won't show them again, and they aren't passed to pull requests from forks.

| Secret | Used for | How to replace it |
| --- | --- | --- |
| `CLOUDFLARE_API_TOKEN` | Deploys and migrations | Create a new Cloudflare API token with Workers Scripts edit, D1 edit, and Account Settings read, then overwrite the secret |
| `DISCORD_TOKEN` | Slash command registration, and the copy Cloudflare holds for the running bot | Reset it in the Discord developer portal, overwrite the secret, then run the workflow with `sync_discord_token=true` |

Resetting the Discord token stops the live bot until the new one reaches Cloudflare, so run the workflow straight away.

## Local development

For code changes and tests, only Node 24 is needed:

```sh
npm ci
npm run check
```
