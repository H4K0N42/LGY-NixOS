# CLAUDE.md

Dieses Repo enthält die NixOS-Konfiguration für die Rechner am LGY (Schul-PCs, Notebooks, Lehrerrechner, Cache- und Server-Maschinen). Die Clients ziehen sich die Konfiguration selbst von GitHub (`H4K0N42/LGY-NixOS`) und bauen sie beim Start neu.

## Git-Workflow (verbindlich)

- **Claude arbeitet ausschließlich auf der Branch `dev`.** Alle Änderungen und Commits passieren auf `dev`. Vor dem Arbeiten mit `git branch --show-current` prüfen und bei Bedarf `git checkout dev`.
- **Niemals direkt auf `main` committen oder pushen.** `main` ist der Stand, den die Rechner im Schulnetz automatisch installieren. Ein Fehler dort landet beim nächsten Neustart auf allen Maschinen.
- **Änderungen von `dev` nach `main` übernehmen nur mit ausdrücklicher Zustimmung des Nutzers.** Erst fragen, dann mergen (oder einen PR `dev` → `main` öffnen). Die Zustimmung gilt jeweils nur für den konkreten Merge, nicht dauerhaft.
- Vor dem Merge nach `main`: kurz zusammenfassen, welche Commits rübergehen (`git log main..dev --oneline`).
- **Nach `main` wird immer per Squash-Merge übernommen** (PR `dev` → `main`, dann `gh pr merge --squash`). Kein normaler Merge-Commit, kein Rebase-Merge.
- Commits werden mit dem GitHub-Account des Nutzers erstellt (in diesem Repo per lokaler `git config user.name`/`user.email` gesetzt), nicht als „Claude“. Claude steht nur als Co-Autor in der Commit-Message: `Co-Authored-By: Claude <noreply@anthropic.com>` (bzw. die jeweils aktuelle Modellbezeichnung). Die Git-Identität nicht ändern und nicht mit `-c user.name=...` überschreiben.
- Nicht force-pushen, keine History von `main` umschreiben. Einzige Ausnahme ist die Sync-Action (siehe unten), Claude selbst pusht nie mit `--force`.
- `dev` wird per GitHub Action (`.github/workflows/sync-dev.yml`) automatisch mit `main` synchronisiert, sobald `main` sich ändert. Hat `dev` danach denselben Inhalt wie `main` (typisch nach einem Squash-Merge), setzt die Action `dev` per Force-Push auf `main` zurück, damit GitHub `dev` nicht dauerhaft als „commits ahead“ anzeigt. Sonst mergt sie `main` in `dev`. Vor dem Arbeiten deshalb `git pull` auf `dev`, um Merge-Konflikte zu vermeiden.
- `flake.lock` wird jeden Samstag automatisch auf `main` aktualisiert (`.github/workflows/update-flake-lock.yml`). `flake.lock` nur anfassen, wenn es ausdrücklich gewünscht ist.

## Aufbau

- `flake.nix` – Einstiegspunkt. Liest den Hostnamen aus `/etc/nixos/hostname` und wählt anhand der Namensbestandteile die Module aus.
- `configs/default.nix` – gemeinsame Konfiguration für alle Rechner (Pakete, Chromium-Richtlinien, Flatpak, Veyon, Update- und Boot-Services).
- `configs/modules/*.nix` – Module pro Rechnertyp:
  - `pc.nix` → Segment `PC`
  - `note.nix` → Segment `NOTE`
  - `lehrer.nix` → Segment `L`
  - `cache.nix` → Segment `CACHE` (Binary-Cache-Server, baut alle Client-Configs)
  - `srv.nix` → Segment `SRV`
- `configs/dotfiles/` – KDE-/GTK-/App-Konfigurationsdateien, die beim Boot verteilt werden.
- `configs/scripts/update.sh` – holt beim Start den aktuellen Stand der ausgecheckten Branch und kopiert `flake.nix`/`flake.lock` nach `/etc/nixos`.
- `configs/scripts/boot/boot.sh` + `variants/*.sh` – Boot-Skript, das je nach Hostname ein Varianten-Skript ausführt.
- `deploy.sh` – Ersteinrichtung eines neuen Rechners (Repo klonen, Hostname setzen, erster Build).

### Hostname → Module

Der Hostname wird an `-` getrennt und in Großbuchstaben umgewandelt. Jede zusammenhängende Kombination von Segmenten wird in `segmentModules` (in `flake.nix`) nachgeschlagen. Beispiel: `PC-L-01` lädt `pc.nix` und `lehrer.nix`. Wer ein neues Modul anlegt, muss es dort eintragen.

### Pfade auf den Zielrechnern

Auf den Rechnern liegt das Repo unter `/etc/nixos/git-config`. Die `flake.nix` wird nach `/etc/nixos/` kopiert und referenziert die Module deshalb über `./git-config/configs/...`. Diese Pfade nicht auf relative Repo-Pfade umstellen.

## Hinweise für Änderungen

- Entwickelt wird unter Windows. `nix` steht lokal nicht zur Verfügung, ein `nixos-rebuild` oder `nix flake check` lässt sich hier also nicht ausführen. Nix-Syntax deshalb sorgfältig von Hand prüfen und dem Nutzer sagen, dass nicht gebaut wurde.
- Geprüft wird über GitHub Actions (`.github/workflows/check.yml`): Bei jedem Push auf `dev` und bei PRs nach `main` laufen `nixfmt --check` und ein `nix eval` für jede Rechnerkombination (`PC`, `NOTE`, `PC-L`, `NOTE-L`, `CACHE`, `SRV`). Nach dem Push das Ergebnis mit `gh run list --branch dev` / `gh run view` prüfen. Vor einem Merge nach `main` muss der Check grün sein.
- Shell-Skripte laufen auf NixOS (`#!/run/current-system/sw/bin/bash`) und brauchen LF-Zeilenenden, kein CRLF.
- Nix-Dateien im bestehenden Stil formatieren (nixfmt, 2 Leerzeichen Einrückung).
- Neue Pakete gehören nach Möglichkeit in das passende Modul, nicht pauschal in `default.nix`.
- Keine Secrets ins Repo. Der Veyon-Public-Key und der öffentliche Cache-Key sind öffentlich und dürfen drin bleiben.
