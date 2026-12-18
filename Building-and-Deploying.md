# Building and Deploying

This page covers getting your theme onto a live site. There are two ways:

- **The simple way:** `stratawp bundle` makes a clean copy (or zip) of the theme. You upload it however you like: the WordPress theme uploader, rsync or your own CI.
- **The built-in way:** `stratawp deploy` uploads the theme over SSH, SFTP or FTP, takes backups, and can roll back.

Start with the simple way. Move to `stratawp deploy` if you want incremental uploads, server backups and rollback.

## Build

```bash
pnpm build
```

This compiles your scripts, styles and blocks into `dist/`. You should see `✓ built in …` and `✓ Compiled 2 block(s) into dist/blocks`.

Never edit `dist/`. It is rebuilt each time, and old hashed files are removed.

## Bundle: a clean copy of the theme

The theme folder holds a lot that a server does not need: `node_modules/`, `src/`, tests and config files. `stratawp bundle` builds the theme and copies only what WordPress needs.

**Step 1. Set the version.** Update `Version:` in `style.css`, for example `Version: 1.1.0`.

**Step 2. Make the bundle.**

```bash
pnpm stratawp bundle --zip
```

You should see:

```
✔ Build complete
✓ 138 files (723.0 KB)
  Theme:    bundle/my-theme
  Manifest: bundle/bundle-manifest.json
  Zip:      bundle/my-theme.zip
```

**What is in it:** `style.css`, `theme.json`, the root PHP files, `screenshot.png`, `readme.txt`, `inc/`, `templates/`, `parts/`, `patterns/`, `styles/`, `assets/`, `dist/` (without source maps) and `vendor/stratawp/core`.

**What is not:** `src/`, `node_modules/`, tests, build configs, dotfiles and secrets.

`bundle-manifest.json` lists every file with its size and SHA-256, so you can check what shipped. The `bundle/` folder is already in the theme's `.gitignore`.

If your design tokens fail the colour contrast check, `bundle` stops before building. See [Developing](Developing#design-tokens-and-themejson).

### Upload the zip in WordPress

1. In the live site's admin, go to **Appearance → Themes → Add New Theme → Upload Theme**.
2. Choose `bundle/my-theme.zip` and click **Install Now**.
3. If the theme is already installed, WordPress offers to replace it. Accept.

### Copy the folder with rsync

```bash
rsync -avz --delete bundle/my-theme/ user@example.com:/var/www/html/wp-content/themes/my-theme/
```

`--delete` removes files on the server that are no longer in the theme. Keep the trailing slashes.

### Deploy from GitHub Actions

This job bundles the theme on every push to `main` and copies it with rsync. Add `SSH_PRIVATE_KEY` and `SSH_KNOWN_HOSTS` (the output of `ssh-keyscan example.com`) as repository secrets.

```yaml
name: Deploy theme
on:
  push:
    branches: [main]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
        with:
          version: 12
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: pnpm
      - run: pnpm install --frozen-lockfile
      - run: pnpm stratawp bundle
      - name: Upload with rsync
        env:
          SSH_PRIVATE_KEY: ${{ secrets.SSH_PRIVATE_KEY }}
          SSH_KNOWN_HOSTS: ${{ secrets.SSH_KNOWN_HOSTS }}
        run: |
          mkdir -p ~/.ssh
          echo "$SSH_PRIVATE_KEY" > ~/.ssh/id_deploy && chmod 600 ~/.ssh/id_deploy
          echo "$SSH_KNOWN_HOSTS" > ~/.ssh/known_hosts
          rsync -az --delete -e "ssh -i ~/.ssh/id_deploy" \
            bundle/my-theme/ user@example.com:/var/www/html/wp-content/themes/my-theme/
```

## Deploy with `stratawp deploy`

`stratawp deploy` builds the theme, uploads only the files that changed since the last deploy, and checks the result.

| Type                 | Use it for                             | Backups and rollback                                                                     |
| -------------------- | -------------------------------------- | ---------------------------------------------------------------------------------------- |
| **SSH** (with rsync) | A VPS or cloud server you can SSH into | Yes. Also flushes the WordPress cache and OPcache, and checks the site after the upload. |
| **SFTP**             | Shared hosting with SFTP               | No backup. To go back, deploy an earlier commit.                                         |
| **FTP**              | Hosts with nothing better              | No backup. Uses TLS (FTPS) unless you turn it off.                                       |

### Step 1. Set up an environment

An **environment** is a named server, such as `production` or `staging`.

```bash
pnpm stratawp deploy:setup
```

It asks for the environment name, the type, the host, your login, and the theme's folder on the server (for example `/var/www/html/wp-content/themes/my-theme`).

For passwords, choose **Environment variables (.env file)**. The config then holds a reference such as `${STRATAWP_DEPLOY_PRODUCTION_PASSWORD}`, and you put the real value in `.env` in your theme folder:

```
STRATAWP_DEPLOY_PRODUCTION_PASSWORD=your-password
```

`.env` is in the theme's `.gitignore`. For SSH, a key file is better than a password.

When you first connect to a server, StrataWP checks its SSH host key against `~/.ssh/known_hosts`, like `ssh` does. `deploy:setup` shows the key's fingerprint and offers to trust it. Compare it with the fingerprint your host publishes before you say yes.

### Step 2. Test the connection

```bash
pnpm stratawp deploy:test production
```

### Step 3. Preview, then deploy

```bash
pnpm stratawp deploy production --dry-run
pnpm stratawp deploy production
```

The deploy prints the environment, host and **remote path**, then asks `Ready to deploy to production?`. Check the remote path before you answer.

### Where settings and state live

| File                                 | What it holds                                                                                                 |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------- |
| `.stratawp-deploy.json` in the theme | The environments `deploy:setup` saves when you run it in a theme folder. Written readable by you only.         |
| `~/.stratawp/deploy-config.json`     | The older, global config shared by every theme. Read only when the theme has no `.stratawp-deploy.json`.      |
| `.env` in the theme                  | Passwords and other values the config references as `${NAME}`                                                 |
| `~/.stratawp/deployments/`           | What each deploy uploaded, kept per theme folder and server. This is how the next deploy knows what changed.  |

**Working on more than one theme?** Run `deploy:setup` in each theme folder: each theme gets its own `.stratawp-deploy.json`, so two themes can both have a `production` environment with different servers. The first time it creates a theme's file, `deploy:setup` lists the environments in the old global file and offers to copy the ones you pick.

**Passwords never go in the config file.** `deploy:setup` writes `${STRATAWP_DEPLOY_<ENV>_PASSWORD}` (and `_PASSPHRASE` for an SSH key) into it. Put the real values in the theme's `.env`.

### What never gets uploaded

Whatever your include and ignore patterns say, these are refused at any depth: `.env` files, StrataWP's config and state files (`.stratawp-*.json`), `.stratawp-snapshots/`, `.stratawp-backups/`, SQL dumps and `auth.json`.

To skip more files, list them in `.deployignore` in the theme folder. It works like `.gitignore`.

### Useful flags

| Flag            | What it does                                                                                                       |
| --------------- | ------------------------------------------------------------------------------------------------------------------ |
| `--dry-run`     | Show what would be uploaded, change nothing                                                                        |
| `--force`       | Do not ask for confirmation                                                                                        |
| `--fresh`       | Upload every file, not just the changed ones. Use it when the server was changed by hand.                          |
| `--no-build`    | Skip the build and use the current `dist/`                                                                         |
| `--no-backup`   | Skip the backup                                                                                                    |
| `--verbose`     | Print debug output                                                                                                 |
| `--clear-baked` | After the upload, clear the Site Editor copies that bake queued. See [Site Editor and Bake](Site-Editor-and-Bake). |

## Roll back

**SSH environments.** Before each deploy, the server keeps a copy of the theme folder in `~/.stratawp-backups/<theme>/`, outside the web root. It keeps the last 3 (set `backup.keepLast` to change this).

```bash
pnpm stratawp rollback production
```

It lists the backups, asks which one, and asks you to confirm. The theme it replaces is kept as another backup, so you can roll back the rollback. The **database is not** rolled back.

**SFTP and FTP environments** have no server backup. Check out an earlier commit and deploy again:

```bash
git checkout v1.0.0
pnpm stratawp deploy production
git checkout main
```

**Local snapshots.** Each deploy also saves a copy of your local theme files in `.stratawp-snapshots/`. List and compare them with `pnpm stratawp rollback:list` and `pnpm stratawp rollback:diff 1 2`.

## Offer one-click updates from GitHub releases

The `Updates` component lets sites that run your theme see **Update available** in WordPress when you publish a GitHub release.

**Step 1.** In `functions.php`, name your repository and zip file:

```php
new Updates( 'your-org/my-theme', 'my-theme.zip' ),
```

**Step 2.** Set `Version:` in `style.css`, then bundle:

```bash
pnpm stratawp bundle --zip
```

**Step 3.** Make a checksum file next to the zip:

```bash
cd bundle
shasum -a 256 my-theme.zip > my-theme.zip.sha256
```

On Linux, use `sha256sum my-theme.zip > my-theme.zip.sha256`.

**Step 4.** Create a GitHub release whose tag matches the version, and attach both files:

```bash
gh release create v1.1.0 my-theme.zip my-theme.zip.sha256 --title "v1.1.0"
```

WordPress checks GitHub every 6 hours. It refuses an update whose checksum does not match, and does not offer a release without one. For a private repository, define `STRATAWP_GITHUB_TOKEN` in `wp-config.php`.

You can also sign releases with an Ed25519 key, so a site only installs zips you signed. See the `Updates` section of the [core README](https://github.com/JonImmsWordpressDev/stratawp-core#readme).

## Copy the database

To copy a database between your computer and a server, see [Database Sync](Database-Sync).
