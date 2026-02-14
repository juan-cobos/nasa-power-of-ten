# Codex Installation

## Install

```bash
# Clone the repo
git clone https://github.com/juan-cobos/nasa-power-of-ten.git ~/.codex/nasa-power-of-ten

# Symlink skills into the universal agent skills directory
ln -s ~/.codex/nasa-power-of-ten/skills/nasa-power-of-ten ~/.agents/skills/nasa-power-of-ten
```

## Update

```bash
cd ~/.codex/nasa-power-of-ten && git pull
```

The symlink ensures changes are instantly visible — no reinstall needed.

## Uninstall

```bash
rm ~/.agents/skills/nasa-power-of-ten
rm -rf ~/.codex/nasa-power-of-ten
```
