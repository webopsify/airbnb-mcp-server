# Publishing & Git Setup

## Switching npm accounts and publishing

You're currently logged into one npm account. To publish `airbnb-mcp-server` under a **different** npm account:

### 1. Log out of the current npm account

```bash
npm logout
```

Confirm with the prompt. If it says "not logged in", you're already logged out.

### 2. Log in with the other npm account

```bash
npm login
```

Use the **username**, **password**, and **email** of the npm account you want to publish to. You may be prompted for an OTP if 2FA is enabled.

### 3. Publish from this directory

```bash
cd /path/to/airbnb-mcp-server
npm run build
npm publish
```

If the package name `airbnb-mcp-server` is already taken on npm by someone else, change the `"name"` in `package.json` (e.g. `@your-npm-username/airbnb-mcp-server`) and use:

```bash
npm publish --access public
```

### Check which npm user you're using

```bash
npm whoami
```

Shows the currently logged-in npm username.

---

## Git config for your personal GitHub account

The git repository root is the **parent** of `airbnb-mcp-server` (`mcp-server-airbnb`). To use your **personal GitHub identity** for commits in this repo (including when working in `airbnb-mcp-server`), set **local** config in the repo root so it applies only to this project:

```bash
cd /Users/manojkumarbonala/Desktop/airbnb_mcp/mcp-server-airbnb

git config user.name "Your Name"
git config user.email "your-personal-github-email@example.com"
```

Use the **name** and **email** that match your GitHub profile (the email can be your GitHub no-reply email, e.g. `username@users.noreply.github.com`).

### Verify

```bash
git config user.name
git config user.email
```

These show the local config for this repo. Future commits here will use this identity.

### Optional: use GitHub CLI to log in

If you use GitHub CLI and want to ensure the right account:

```bash
gh auth status
gh auth login
```

Then set `user.name` and `user.email` as above to match that account.
