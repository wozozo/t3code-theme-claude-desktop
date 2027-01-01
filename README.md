# Claude Desktop Gothic

A Claude Desktop-style theme for T3 Code, with light and dark variants. Assistant messages use a sans-serif (gothic) font instead of a serif one, and Japanese text prefers Hiragino Sans.

## Install

```sh
mkdir -p ~/.t3/userdata/themes
curl -fsSL https://raw.githubusercontent.com/wozozo/t3code-theme-claude-desktop/main/claude-desktop-gothic.json \
  -o ~/.t3/userdata/themes/claude-desktop-gothic.json
```

Then select **Claude Desktop Gothic** in Settings → Appearance.

### Use a local clone

To have edits and `git pull` apply without copying the file, link the whole themes directory to a clone. T3 Code ignores theme files that are symlinks themselves, so link the directory, not the JSON file.

`~/.t3/userdata/themes` must not exist yet. If it does, move any themes you want to keep into the clone, then remove the directory.

```sh
git clone https://github.com/wozozo/t3code-theme-claude-desktop.git
ln -s "$PWD/t3code-theme-claude-desktop" ~/.t3/userdata/themes
```

Themes you publish from T3 Code are then written to the clone.

---

Unofficial. Not affiliated with Anthropic or T3 Code.
