# GitHub HTTPS with SSH Exception for a Personal Account

Use HTTPS for GitHub repositories by default, while keeping repositories owned by `andrewalevin` on SSH (Bitwarden SSH Agent).

This prevents public repositories such as Homebrew and third-party taps from depending on the Bitwarden SSH Agent.

## ⚙️ Configure Git

Add a global rewrite from GitHub SSH URLs to HTTPS:

```bash
git config --global url."https://github.com/".insteadOf "git@github.com:"
```

Add a longer-prefix exception for your own GitHub account:

```bash
git config --global url."git@github.com:andrewalevin/".insteadOf "git@github.com:andrewalevin/"
```

Git applies the longest matching `insteadOf` prefix. Therefore, repositories owned by `andrewalevin` remain SSH, while other `git@github.com:` URLs are rewritten to HTTPS.

## 🔎 Verify

Inspect the configured rules:

```bash
git config --global --get-regexp '^url\.'
```

Expected rules:

```text
url.https://github.com/.insteadOf git@github.com:
url.git@github.com:andrewalevin/.insteadOf git@github.com:andrewalevin/
```

Test Homebrew:

```bash
brew update
```

## 🧰 Troubleshooting

If a reverse rewrite was accidentally added (HTTPS back to SSH), remove it:

```bash
git config --global --unset-all 'url.git@github.com:.insteadOf' 'https://github.com/'
```

Then inspect the rules again:

```bash
git config --global --get-regexp '^url\.'
```

If a repository still uses SSH, inspect its remote URL and test the rewritten URL:

```bash
git -C /path/to/repository remote -v
GIT_TRACE=1 git ls-remote "$(git -C /path/to/repository remote get-url origin)" HEAD
```

## ⚠️ Notes

- This rewrite applies to GitHub URLs in the `git@github.com:` form.
- Your own `andrewalevin` repositories still require the Bitwarden SSH Agent for SSH operations.
- HTTPS access to private repositories still requires appropriate GitHub credentials and permissions.
