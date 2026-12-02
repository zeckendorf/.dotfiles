# SSH keys on this Mac (instructions for agents)

Two keys, two GitHub accounts. Never print, copy or move the private keys.

| Key | Use | GitHub account | Repos |
|---|---|---|---|
| `id_ed25519` (default) | Ceres Industries work | `ceres-sam` | `github.com/ceres-industries/*` |
| `id_ed25519_civ` | Civilian / personal use | `zeckendorf` | personal repos, e.g. `github.com/zeckendorf/.dotfiles` |

- The default key is what `ssh` and `git` use when nothing else is said, so Ceres repos need no extra setup.
- The `civ` key is not loaded by default. Use it per command, for example:

  ```bash
  GIT_SSH_COMMAND="ssh -i ~/.ssh/id_ed25519_civ -o IdentitiesOnly=yes" git push origin master
  ```

  A push to a personal repo with the default key fails with "Please make sure you have the correct access rights".
- Check which account a key reaches: `ssh -i ~/.ssh/<key> -o IdentitiesOnly=yes -T git@github.com` answers "Hi <account>!".
- The GitHub CLI (`gh`) and the HTTPS credential in the keychain are logged in as `ceres-sam` (Ceres).
- Git's global identity (`~/.gitconfig`, a link to `~/.dotfiles/.gitconfig`) is `Sam Zeckendorf <sam@ceres.industries>`
  since Dec 2, 2026. For a personal repo that should carry a personal address, set it in that repo with
  `git config user.email ...`; do not change the global one.
