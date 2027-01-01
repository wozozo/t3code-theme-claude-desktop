# Claude Desktop Gothic

A Claude Desktop-style theme for T3 Code, with light and dark variants. Assistant messages use a sans-serif (gothic) font instead of a serif one, and Japanese text prefers Hiragino Sans.

## Install

Link the whole themes directory to a clone, so edits and `git pull` apply without copying the file. T3 Code ignores theme files that are symlinks themselves, so link the directory, not the JSON file.

`~/.t3/userdata/themes` must not exist yet. If it does, move any themes you want to keep into the clone, then remove the directory.

```sh
git clone https://github.com/wozozo/t3code-theme-claude-desktop.git
mkdir -p ~/.t3/userdata
ln -s "$PWD/t3code-theme-claude-desktop" ~/.t3/userdata/themes
```

Then select **Claude Desktop Gothic** in Settings → Appearance.

Themes you publish from T3 Code are then written to the clone.

---

Unofficial. Not affiliated with Anthropic or T3 Code.
