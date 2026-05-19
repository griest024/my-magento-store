# Magento AI Starter — Hyvä

A starter for building on [Magento® Open Source](https://www.magento-opensource.com/)
with the [Hyvä](https://www.hyva.io/) frontend, pre-wired for
[GitHub Codespaces](https://github.com/features/codespaces),
[GitHub Actions](https://github.com/features/actions), and
[Claude Code](https://claude.com/claude-code).

> **Starter kit, not a production store.** This is a learning and
> prototyping baseline. Going to production needs hosting, SSL,
> payments, performance tuning, and a security review. You can grow
> this into a real store — just not on day one.

---

## Quickstart

Click **Code → Codespaces → Create codespace on main**. Wait for the
devcontainer to build, then continue in the Codespace terminal.

### 1. It's started — now what?

#### a. Create a free Hyvä account

[Sign up at hyva.io →](https://www.hyva.io/customer/account/create/) —
the default theme is free, you just need an account.

![Hyvä signup](https://magento2-ai-starter.graycore.io/assets/01-hyva-signup.webp)

#### b. Paste your composer credentials

Hyvä's account dashboard shows you two `composer config` commands.
Paste both into the Codespace terminal — they wire up auth and add the
private packagist repository to `composer.json`:

```bash
composer config --auth http-basic.hyva-themes.repo.packagist.com YOUR_USER YOUR_TOKEN
composer config repositories.private-packagist composer https://hyva-themes.repo.packagist.com/YOUR_HASH/
```

![Composer commands from Hyvä dashboard](https://magento2-ai-starter.graycore.io/assets/02-hyva-composer-commands.webp)

#### c. Install dependencies

```bash
composer install
```

#### d. Install Magento

```bash
.devcontainer/magento2-devcontainer/bin/setup-install.sh | bash
```

This brings up MySQL / Redis / Elasticsearch and runs
`bin/magento setup:install`. ~5 minutes the first time.

### 2. See the storefront

When boot finishes, Codespaces forwards the store port. Click the
**Open in Browser** toast, or use the **PORTS** tab.

![Codespaces port-forward toast](https://magento2-ai-starter.graycore.io/assets/03-port-forward.webp)

### 3. Run Claude

```bash
claude
```

This launches [Claude Code](https://claude.com/claude-code) inside the
Codespace — the terminal coding agent that already knows your repo.

### 4. Swap to the Hyvä theme

```bash
bin/magento config:set design/theme/theme_id 4
bin/magento cache:clean
```

Refresh your storefront — you're now on Hyvä.

![Storefront rendered with Hyvä](https://magento2-ai-starter.graycore.io/assets/04-hyva-storefront.webp)

### 5. Make a change with Claude

In the `claude` prompt:

> Change the homepage CMS block to say "My new store".

Claude will find the right block and update it. Refresh the storefront
to see the change.

---

## Configure once

### Persist your Hyvä credentials across Codespaces

Skip step 1b on every new Codespace by storing your auth as a secret:

1. Repo → **Settings** → **Secrets and variables** → **Codespaces**
2. Add a secret named `COMPOSER_AUTH` containing the JSON that Hyvä's
   dashboard generates, e.g.:
   ```json
   {
     "http-basic": {
       "hyva-themes.repo.packagist.com": { "username": "YOUR_USER", "password": "YOUR_TOKEN" }
     }
   }
   ```
3. New Codespaces expose it as the `$COMPOSER_AUTH` environment
   variable, which composer reads natively — no extra setup.

![Adding a Codespaces secret](https://magento2-ai-starter.graycore.io/assets/05-codespaces-secret.webp)

---

## What's in here

- **[Magento Open Source](https://www.magento-opensource.com/)** (latest GA) —
  installed at the repo root via `composer create-project` against the
  [Mage-OS mirror](https://mirror.mage-os.org/).
- **[Hyvä default theme](https://www.hyva.io/)** —
  [`hyva-themes/magento2-default-theme`](https://hyva-themes.repo.packagist.com/).
- **[Devcontainer](https://github.com/graycoreio/magento2-devcontainer)** —
  VS Code / [Codespaces](https://github.com/features/codespaces) config.
- **[Pre-fabricated CI](https://github.com/graycoreio/github-actions-magento2/blob/main/docs/workflows/check-store.md)** —
  `.github/workflows/check-store.yml` runs unit tests, coding standard,
  and a smoke test on every push and pull request.
- **[release-please](https://github.com/googleapis/release-please)** —
  cuts versioned releases from your conventional-commit history.
- **[Dependabot](https://docs.github.com/en/code-security/dependabot)** —
  keeps [composer](https://getcomposer.org/) and
  [GitHub Actions](https://github.com/features/actions) dependencies fresh.

---

Magento® is a registered trademark of Adobe Inc. This project is not
affiliated with or endorsed by Adobe.
