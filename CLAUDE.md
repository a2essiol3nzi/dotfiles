# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Dotfiles personali per il laptop `ZeNix` (NixOS, tastiera e locale italiani): configurazione di sistema in `nixos-dotfiles/` (vedi il suo `CLAUDE.md`), config dei compositor Wayland e dei tool utente, sorgenti suckless. Commenti e messaggi sono per lo più in italiano, il `README.md` è in inglese.

## Come le config arrivano nel sistema

Ci sono tre meccanismi distinti: capire quale vale prima di modificare un file.

1. **Symlink `~/.config/<dir>` → repo.** Attivi: `fastfetch`, `helix`, `kitty`, `mango`, `niri`, `sway`, `wallust`, `zsh`. Per queste una modifica nel repo è subito live. Le altre directory (`alacritty`, `foot`, `tmux`, `tofi`, `fontconfig`, `wal`) non sono linkate su questa macchina.
2. **Home Manager** (`nixos-dotfiles/home.nix`) genera `~/.zshrc` e `~/.zshenv` dallo store. Richiede un rebuild.
3. **Build manuale** per i suckless (`dwm`, `dmenu`, `slock`, `slstatus`): `sudo make clean install` nella directory. Si modifica `config.h`; le patch applicate stanno in `<tool>/Patches/`. È la parte legacy, dell'epoca Arch.

`zsh/.zshrc` **non è quello attivo** su NixOS: è la versione portabile per altre distro. Quella usata è `programs.zsh` in `home.nix`, che carica solo i plugin (submodule git) e history/compdump da `zsh/`. Alias e impostazioni di shell vanno tenuti allineati nei due file (gli alias di rebuild compaiono anche in `programs.bash`).

`dotInstall.sh` (gitignored, solo locale) linka ogni directory non esclusa in `~/.config` e sostituisce `~/.zshrc` con la versione portabile: non eseguirlo su NixOS senza richiesta esplicita, perché scavalcherebbe Home Manager.

Il `README.md` è in parte datato: parla di Arch Linux e di `dwl`, che non è presente nel repo.

## Desktop Wayland

- Sway è la sessione di default (`greetd`), niri è l'alternativa; `mango/` è una terza config il cui compositor non è installato dal flake.
- Ogni compositor lancia una sua variante di waybar da `<compositor>/waybar/<variante>/`: sway usa `sway-dwl`, niri usa `niri-mine`. Le altre varianti sono inattive: controllare la riga `waybar -c` nella config prima di editare.
- **Colori:** `wallust` genera `~/.cache/wallust/colors-{sway,niri,kitty}` dai template in `wallust/templates/`, e le config li includono (niri con path assoluto `/home/axel/...`). Per cambiare la palette si toccano i template, non i file in cache. Un nuovo target va dichiarato in `wallust/wallust.toml`. `wal/` è il vecchio setup pywal.
- Alcuni script sono referenziati tramite `$HOME/Projects/Dotfiles/...` (es. `scripts/screenshot.sh`): il percorso del repo è hardcoded anche negli alias nix.
- `mango/` punta a `Projects/Dotfiles/waybar/OtherBars/...`, percorso che non esiste.
- `sway/config.orig.txt` è una copia di riferimento tracciata, non la config caricata.

## Verifiche

Non ci sono test né linter. Per validare le config:

```bash
sway -C -c sway/config              # sintassi sway
niri validate -c niri/config.kdl    # sintassi niri
swaymsg reload                      # ricarica la sessione sway (niri ricarica da solo)
```

## Altro

- `compress_walls.sh` ricomprime in JPG (ed **elimina gli originali**) le immagini oltre 50 MB in `wallpapers/`. I `README.md` in `wallpapers/` e `wallpapers/art/` sono gallerie da aggiornare quando si aggiungono sfondi.
- `zsh/.zsh_history` è un file privato (ignorato da git) dentro il repo: non leggerlo né includerlo in ricerche.
