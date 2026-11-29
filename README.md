# .dotfiles

This is essentially a dump land for my dotfiles, act as a backup if I ever fucked up a thing
while configurating my lovely Archcraft. You might find these as messy, as these are mine nevertheless.

If you want to use my configs, go ahead, but caution:
use them on **full responsibility**.

## How to Use

This repo's directory replicates the `$HOME` directory, so to stow them, you just do:

```bash
stow -t ~ .
```

For explicit dotfiles picking and verbose info:

```bash
stow -n -v -t ~ --dotfiles .
```

[.stow-local-ignore](.stow-local-ignore) is used to ignore certain unrelated files/folders,
such as the README.md and LICENSE. Additionally, the `--dotfiles .` flag is added to make
sure that only dotfiles (. prefixed files) are stowed.

## Contents

These are all the list of program that has its own spaces in this dotfiles repo:

- Neovim (contains both local and Lazy plugin config)
- Git
- bspwm _and_ sxhkd
- Zsh (with Oh-My-Zsh)
- Tmux
- Niri
- Waybar
- Mako

That's it. Goodbye folks.
