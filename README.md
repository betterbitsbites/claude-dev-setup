# claude-dev-setup

Schritt-für-Schritt vom frisch installierten **Manjaro KDE Plasma** zur Arbeitsumgebung mit **Claude Code**, **Claude Desktop** und **GitHub** – inkl. Werkzeugen für Home-Assistant-Add-ons, pfSense-Pakete und Android-Debugging.

> Alle Befehle als normaler Benutzer im Terminal (Konsole). `sudo` nur wo angegeben.

---

## 1. System aktualisieren

```bash
sudo pacman-mirrors --fasttrack && sudo pacman -Syyu
```

Danach neu starten.

## 2. Basis-Pakete

Werkzeuge, die Claude Code ständig selbst aufruft (Suche, JSON, Git, Python, Node …):

```bash
sudo pacman -S --needed base-devel git github-cli yay \
  ripgrep fd jq yq curl wget unzip zip rsync openssh \
  python python-pip uv nodejs npm \
  shellcheck yamllint tmux htop bind nmap sqlite \
  wl-clipboard xclip
```

| Paket | Wofür |
|---|---|
| `ripgrep`, `fd` | schnelle Datei-/Codesuche |
| `jq`, `yq` | JSON/YAML in der Shell |
| `github-cli` (`gh`) | Issues, PRs, Releases direkt aus Claude |
| `uv` | Python-Tools & MCP-Server per `uvx` |
| `nodejs`, `npm` | JS-Tools, ältere MCP-Server per `npx` |
| `shellcheck`, `yamllint` | Linting für Skripte und HA-YAML |
| `wl-clipboard`, `xclip` | Bilder/Screenshots in Claude Code einfügen (Wayland/X11) |

## 3. Git & GitHub

```bash
git config --global user.name  "Dein Name"
git config --global user.email "du@example.com"
git config --global init.defaultBranch main

ssh-keygen -t ed25519 -C "manjaro-desktop"
gh auth login            # GitHub.com → SSH → vorhandenen Key hochladen → Browser-Login
gh auth status
```

## 4. Claude Code (CLI)

Offizieller Native-Installer (aktualisiert sich selbst):

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

Neues Terminal öffnen, dann:

```bash
claude --version
claude          # beim ersten Start Login im Browser (Pro/Max/Team)
```

Falls `claude` nicht gefunden wird: `~/.local/bin` in den `PATH` aufnehmen  
(`echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc` bzw. `~/.zshrc`).

## 5. Claude Desktop (optional)

Offiziell gibt es nur ein `.deb` für Ubuntu/Debian (Beta). Für Manjaro gibt es ein Community-Paket im AUR, das das offizielle `.deb` umpackt:

```bash
yay -S claude-desktop
```

MCP-Konfiguration der Desktop-App: `~/.config/Claude/claude_desktop_config.json`  
(App vor dem Bearbeiten beenden, sonst überschreibt sie die Datei).

## 6. MCP-Server (Beispiel Home Assistant)

Eigenen HA-Benutzer + Long-Lived-Token anlegen, dann in Claude Code:

```bash
claude mcp add homeassistant \
  -e HOMEASSISTANT_URL=http://homeassistant.local:8123 \
  -e HOMEASSISTANT_TOKEN=<token> \
  -- uvx ha-mcp@latest

claude mcp list
```

Für Claude Desktop denselben Eintrag in `claude_desktop_config.json` unter `mcpServers` eintragen.

---

## 7. Home-Assistant-Add-ons entwickeln

Docker + Multi-Arch-Builds (aarch64/armv7 über QEMU):

```bash
sudo pacman -S --needed docker docker-buildx docker-compose \
  qemu-user-static qemu-user-static-binfmt
sudo systemctl enable --now docker
sudo usermod -aG docker $USER      # danach ab- und wieder anmelden
docker run --rm hello-world
```

Add-on lokal mit dem offiziellen HA-Builder testen (im Repo-Root):

```bash
docker run --rm --privileged \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v "$PWD":/data \
  ghcr.io/home-assistant/amd64-builder --amd64 --test --target /data/<addon-ordner>
```

Optional: `uv tool install pre-commit` für Lint-Hooks im Repo.

## 8. pfSense-Pakete entwickeln

pfSense-Pakete sind PHP + XML auf FreeBSD. Lokal reicht für Syntax-Checks und Deployment:

```bash
sudo pacman -S --needed php sshpass libxml2
php -l datei.inc                    # PHP-Syntax prüfen
xmllint --noout paket.xml           # XML prüfen
```

- SSH-Key auf der pfSense hinterlegen (*System → User Manager → admin → Authorized SSH Keys*), dann `ssh admin@pfsense` / `scp` / `rsync` zum Testen.
- Für echte `.pkg`-Builds: FreeBSD-VM (z. B. auf Proxmox) mit passender pfSense-Basisversion.

## 9. Android-Debugging

```bash
sudo pacman -S --needed android-tools android-udev scrcpy jdk17-openjdk
sudo usermod -aG adbusers $USER     # ab- und wieder anmelden
```

Am Handy: *Entwickleroptionen → USB-Debugging* aktivieren, dann:

```bash
adb devices          # Gerät bestätigen
adb logcat           # Logs
scrcpy               # Bildschirm spiegeln/steuern
```

Für App-Builds (Gradle) optional das SDK aus dem AUR: `yay -S android-sdk-cmdline-tools-latest`.

### Wireless Debugging & Handy-Auswahl (`bin/phone`)

Der Port von *Wireless Debugging* ändert sich bei jedem Einschalten, und das `adb` aus `android-tools` ist ohne mDNS gebaut (`adb mdns` geht nicht). Das Skript [`bin/phone`](bin/phone) findet die Handys deshalb per Avahi (WLAN) bzw. `adb devices` (USB), zeigt bei mehreren ein Auswahlmenü und startet `scrcpy`.

```bash
sudo pacman -S --needed avahi
sudo systemctl enable --now avahi-daemon

mkdir -p ~/.local/bin
curl -fsSL https://raw.githubusercontent.com/betterbitsbites/claude-dev-setup/main/bin/phone \
  -o ~/.local/bin/phone
chmod +x ~/.local/bin/phone
```

Einmalig pro Handy koppeln: *Entwickleroptionen → Wireless Debugging → Gerät über Kopplungscode koppeln*, dann `adb pair <ip>:<port>` mit dem angezeigten Code.

| Aufruf | Wirkung |
|---|---|
| `phone` | ein Handy → direkt starten, mehrere → Menü |
| `phone pixel` | nach Name filtern |
| `phone usb` / `phone wifi` | nur USB / nur WLAN |
| `phone all` | ein scrcpy-Fenster pro Gerät |
| `PHONE_ASK=1 phone` | Menü immer anzeigen |
| `phone usb --turn-screen-off` | weitere Optionen gehen an scrcpy |

Hinweise: Handy und PC müssen im selben Subnetz/VLAN sein (sonst Avahi-Reflector auf der pfSense). Im Handy unter *Über das Telefon → Gerätename* eindeutige Namen vergeben. Feste DHCP-Leases halten die IPs stabil.

---

## 10. Feinschliff für Claude Code

- **Globale Regeln** in `~/.claude/CLAUDE.md` (z. B. Sprache, Commit-Stil, „keine Session-Links in Commits“).
- **Projektregeln** pro Repo in `AGENTS.md`; `CLAUDE.md` verweist nur darauf (siehe [Abschnitt 11](#11-repos-werkzeugneutral-machen-codex-opencode-)).
- **Berechtigungen** in `~/.claude/settings.json`, z. B. häufige Befehle freigeben:

```json
{
  "permissions": {
    "allow": ["Bash(git status)", "Bash(git diff:*)", "Bash(rg:*)", "Bash(gh pr view:*)"]
  }
}
```

- Im Terminal: `Shift+Tab` wechselt den Berechtigungsmodus, `/help` zeigt alle Befehle.

## 11. Repos werkzeugneutral machen (Codex, OpenCode …)

**Warum:** Regeln, Skills und Testlauf sollen nicht an Claude Code hängen. Beim Wechsel auf ein anderes Tool wird dann nur der kleine Tool-Teil neu gemacht, nicht das ganze Regelwerk.

### Gründe

Anstoß und Methodik stammen aus dem Artikel [„DeClaude Engineering“ von Arcos](https://x.com/0xarcos/status/2135360121236582854) (22.12.2026). Sein Kern: Das Modell ist gemietet, das Drumherum (*Harness*: Regeln, Skills, Tools, Prüfungen) gehört einem selbst. Es geht nicht darum, Claude abzuschaffen, sondern jederzeit wechseln zu können.

- **Anbieter ändern Modelle kurzfristig.** Seit Opus 5.6 (21.12.2026) blockt Anthropic Forschung am LLM-Vortraining und gibt solche Anfragen an ein älteres Modell weiter ([Ankündigung](https://www.anthropic.com/news/expanding-safeguards-ai-research)). Die Projekte hier betrifft das nicht. Es zeigt aber, dass sich ein Modell ändern kann, ohne dass man es selbst entscheidet.
- **Das Harness beeinflusst das Ergebnis.** In einem Vergleich von 20 Harnesses mit 6 offenen Modellen lagen bei gleichem Modell laut Artikel 10 bis 36 Punkte zwischen dem besten und dem schlechtesten. Einschränkung: Sechs Harnesses teilen sich den ersten Platz, und viele große Abstände gehen auf bekannte Unverträglichkeiten zurück ([Auswertung](https://s5labs.io/resources/insights/harness-leaderboard-coding-agents-open-models/)). Ein schlechtes Harness schadet also, unter den guten entscheidet eher, wie leicht man wieder wegkommt.
- **Der Preis pro Token sagt wenig über die Kosten pro Aufgabe**, weil Modelle unterschiedlich viele Tokens verbrauchen. Vergleichen lässt sich das nur mit eigenen Aufgaben, und dafür muss das Repo in beiden Tools laufen.

### Methodik

1. **Eine Quelle:** Regeln, Skills und Prüfung gibt es je einmal in neutraler Form.
2. **Tool-Dateien erzeugen,** nie von Hand ändern. Ein neues Tool ist dann nur ein weiterer Schritt in `sync.py`.
3. **Regeln kurz halten und begründen.** Weglassen, was der Agent im Code selbst sieht.
4. **„Fertig“ ist ein Exit-Code,** kein Satz des Agenten. Nach drei Fehlschlägen übernimmt ein Mensch.
5. **Vor einem Wechsel testen:** fünf eigene, schon erledigte Aufgaben in beiden Tools lösen lassen, jede dreimal, weil ein einzelner Lauf viel Zufall enthält. Notieren: bestanden, Dauer, Kosten, nachgebesserte Zeilen.

### Aufbau pro Repo

| Datei | Zweck | Warum so |
|---|---|---|
| `AGENTS.md` | alle Projektregeln, jede mit Begründung („weil …“) | Den Dateinamen lesen viele Tools; mit Begründung kann ein Agent auch Fälle einordnen, die die Regel nicht nennt |
| `CLAUDE.md` | nur die Zeile `@AGENTS.md` | Claude Code liest so dieselben Regeln, nichts steht doppelt |
| `.agents/skills/<name>/SKILL.md` | Skills im offenen [Agent-Skills-Format](https://agentskills.io/specification) | nur Felder, die nicht an ein einzelnes Tool gebunden sind |
| `harness/gate.json` | Liste der Prüfungen (Tests, Linter) | das Einzige am Harness, was sich pro Repo unterscheidet |
| `harness/gate.py` | führt die Prüfungen aus | „Fertig“ heißt: Prüfungen bestanden, nicht: der Agent sagt es |
| `harness/sync.py` | erzeugt `CLAUDE.md`, `.claude/skills/` und die Stop-Hooks für Claude Code und Codex | eine Quelle; für ein weiteres Tool kommt hier ein Schritt dazu |

Regeln und Skills nur in den neutralen Dateien ändern, danach:

```bash
python3 harness/sync.py           # Tool-Dateien neu erzeugen
python3 harness/sync.py --check   # nur prüfen, ob sie aktuell sind
python3 harness/gate.py           # Prüfungen ausführen (--force: auch ohne Änderung)
```

### Was `gate.py` zurückgibt

| Exit-Code | Bedeutung |
|---|---|
| 0 | bestanden, oder seit dem letzten Bestehen unverändert (dann wird nicht neu getestet, sonst liefe die Suite nach jeder Antwort) |
| 2 | fehlgeschlagen, Meldung auf stderr; der Agent soll nachbessern |
| 1 | ein Mensch muss ran: dritter Fehlschlag in Folge (`harness/FAILED` wird angelegt) oder ein Werkzeug fehlt (zählt nicht als Versuch) |

Der dritte Fehlschlag endet absichtlich nicht mit 2, weil der Agent sonst nie aufhören dürfte. `harness/FAILED` verschwindet beim nächsten Bestehen; von Hand löschen gibt drei neue Versuche. Die ganze Ausgabe steht in `harness/last.log`. Auf stdout steht immer nur `{}`, weil Codex vom Stop-Hook nur JSON annimmt; alle Meldungen gehen auf stderr.

### Stop-Hook

Der Hook startet `gate.py`, sobald der Agent fertig sein will. Bei Exit-Code 2 arbeitet er mit der Fehlermeldung weiter. `sync.py` trägt ihn ein und lässt alle anderen Einstellungen in den Dateien stehen:

| Tool | Datei | Danach |
|---|---|---|
| Claude Code | `.claude/settings.json` | mit `/hooks` prüfen, ob er geladen ist ([Doku](https://code.claude.com/docs/en/hooks)) |
| Codex | `.codex/hooks.json` | mit `/hooks` freigeben, vorher läuft er nicht ([Doku](https://learn.chatgpt.com/docs/hooks.md)) |

Vor der ersten Sitzung `python3 harness/gate.py` einmal von Hand ausführen, weil der Agent sonst an Fehlern hängen bleibt, die schon vorher da waren.

### Stand für Codex und OpenCode

- **Codex** liest `AGENTS.md` und `.agents/skills/` direkt, dazu kommt der erzeugte Stop-Hook. Das Format folgt der Doku, in Codex selbst ist es noch nicht ausprobiert.
- **MCP-Server** überträgt `sync.py` nicht, weil keins der Repos welche konfiguriert.
- **Noch offen:** `gate.py` und `sync.py --check` laufen nicht automatisch auf GitHub. Sinnvoll wäre das, weil der Agent nach drei Fehlschlägen trotzdem aufhören darf.
- **Größe:** Laut Artikel liest Codex höchstens 32 KiB Regeln, der Rest fällt ohne Meldung weg. Die längste `AGENTS.md` hier hat rund 24 KB.
- **OpenCode** liest `AGENTS.md` und die Skills laut Artikel ebenfalls, hat aber ein eigenes Hook-System.

### Umstellung am 23.12.2026

Umgestellt per Pull Request (Branch `neutral-agent-files`), damit `main` bis zur Durchsicht unverändert bleibt:

| Repo | Regeln | Prüfungen in `gate.json` |
|---|---|---|
| [aur-malware-audit](https://github.com/betterbitsbites/aur-malware-audit/pull/4) | aus `CLAUDE.md` verschoben | Tests, shellcheck |
| [ha-timekprnext](https://github.com/betterbitsbites/ha-timekprnext/pull/5) | aus `CLAUDE.md` verschoben | pytest für `protocol`, `tk-agent`, `tk-budget` |
| [pfsense-limiter-toolkit](https://github.com/betterbitsbites/pfsense-limiter-toolkit/pull/51) | aus `CLAUDE.md` verschoben | Tests, Übersetzungen |
| [pfSense-vpn-client-manager](https://github.com/betterbitsbites/pfSense-vpn-client-manager/pull/2) | aus `CLAUDE.md` verschoben | Tests, Übersetzungen |
| [schulausfall](https://github.com/betterbitsbites/schulausfall/pull/14) | neu, aus der README | pytest |
| [schulausfall-tracker](https://github.com/betterbitsbites/schulausfall-tracker/pull/10) | neu, aus der README | pytest |

- **Notiz-Repos** haben nur `AGENTS.md` und `CLAUDE.md` bekommen, weil es dort nichts zu testen gibt.
- **Repos ohne Regeln und ohne automatische Tests** (auch dieses) blieben unverändert, weil es nichts zu verschieben gab.
- **Skills** lagen in keinem Repo. `.agents/skills/` enthält deshalb erst eine Formatvorlage.
- **Begründungen**, die vorher nirgends standen, sind erschlossen und beim Durchsehen der Pull Requests zu prüfen.

Beim ersten Lauf aufgefallen:

- **pfsense-limiter-toolkit:** `filterload_test.php` schlug unter PHP 8.3 fehl, weil PHP die Dateizeit zwischenspeichert. Mit `clearstatcache()` im Test behoben.
- **pfSense-vpn-client-manager:** `tests/run.sh` bricht ab, wenn die PHP-Erweiterung `gettext` geladen ist, weil die Test-Stubs `gettext()` selbst definieren. Ohne die Erweiterung laufen die Tests durch.
- **ha-timekprnext:** 14 Tests von `tk-agent` scheiterten nur an der Cloud-Umgebung der Umstellung. Ein Lauf auf dem eigenen Rechner steht noch aus.

## Kurz-Check

```bash
claude --version && gh auth status && docker info >/dev/null && adb version && uv --version
```

Alles grün → fertig.
