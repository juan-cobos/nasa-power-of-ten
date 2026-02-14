# OpenCode Installation

## Install

```bash
# Clone the repo
git clone https://github.com/juan-cobos/nasa-power-of-ten.git ~/.config/opencode/nasa-power-of-ten

# Symlink skills into OpenCode's skill discovery path
ln -s ~/.config/opencode/nasa-power-of-ten/skills/nasa-power-of-ten ~/.config/opencode/skills/nasa-power-of-ten
```

## Update

```bash
cd ~/.config/opencode/nasa-power-of-ten && git pull
```

The symlink ensures changes are instantly visible — no reinstall needed.

## Uninstall

```bash
rm ~/.config/opencode/skills/nasa-power-of-ten
rm -rf ~/.config/opencode/nasa-power-of-ten
```
