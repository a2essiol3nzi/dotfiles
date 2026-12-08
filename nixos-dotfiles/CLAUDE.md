# CLAUDE.md

Flake NixOS per l'unico host `ZeNix` (x86_64, LUKS + btrfs), utente `axel`, con Home Manager integrato come modulo NixOS (non standalone).

## Comandi

Dalla root del repo:

```bash
# Verifica senza attivare e senza sudo
nixos-rebuild build --flake ./nixos-dotfiles#ZeNix

# Attivazione (richiedono sudo: farle eseguire all'utente)
sudo nixos-rebuild switch --flake ./nixos-dotfiles#ZeNix   # alias: nrs
sudo nixos-rebuild boot --flake ./nixos-dotfiles#ZeNix     # alias: nrb

nix flake update --flake ./nixos-dotfiles                  # alias: nuf
```

`nixos-rebuild build` crea un symlink `result` nella directory corrente: rimuoverlo dopo. Il flake vede solo i file tracciati da git, quindi un nuovo `.nix` va aggiunto con `git add` prima del build.

## Struttura

- `flake.nix`: stable `nixos-26.05` come base; `nixpkgs-unstable` passato a `home.nix`; input esterni `zen-browser`, `home-manager`, `hermes-agent`. `hermes-agent` di proposito **non** ha `follows = "nixpkgs"`.
- `configuration.nix`: livello di sistema (boot, rete, greetd, sway/niri, audio, security wrapper).
- `home.nix`: pacchetti utente, shell, GPG, tema, variabili d'ambiente. Da `unstable` arriva ad esempio `claude-code`. I flag `enableCodex` e `enableVisualParadigm` attivano i pacchetti locali.
- `packages/` e `connect-tunnel.nix`: derivation scritte a mano da binari upstream.

## Pacchetti locali

Aggiornare versione significa cambiare `version` (e `build` per Visual Paradigm) insieme all'`hash`.

- `packages/codex.nix`: ha `dontFixup = true` perché i manifest upstream contengono hash dei file; non patchare i binari. L'`installCheckPhase` verifica layout, hash e versione.
- `packages/visual-paradigm.nix`: eseguito dentro `buildFHSEnv`; una libreria mancante va aggiunta a `targetPkgs`.
- `connect-tunnel.nix` (VPN SonicWall): riscrive stringhe dentro i `.class` del jar, con `assert` sul numero di occorrenze che si rompono a un cambio di versione. Dipende dal wrapper `security.wrappers.AvConnect` e da `environment.pathsToLink = [ "/libexec" ]` in `configuration.nix`: vanno modificati insieme.

## Convenzioni

- `system.stateVersion` e `home.stateVersion` restano `26.05` anche dopo gli aggiornamenti.
- `hardware-configuration.nix` è generato: non modificarlo a mano.
