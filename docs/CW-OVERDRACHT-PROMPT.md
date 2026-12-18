# Overdracht naar het C&W Claude-account: prompt voor Claude Code

Gebruik: log eerst in met je C&W-account (`claude /login`, kies het Enterprise-account).
Controleer met `/status` dat je op het C&W-account zit. Plak daarna alles onder de streep in Claude Code.

---

Je zet mijn werkomgeving op voor mijn nieuwe C&W Enterprise-account. Werk stap voor stap, vraag bevestiging voor je iets aanmaakt of overschrijft, en maak NIETS aan buiten de mappen hieronder.

## Regels
- Scheid werk en privé strikt. Alleen C&W-gerelateerde inhoud komt in dit account. Geen persoonlijke data, geen Spotify, geen privé-mail of -agenda.
- Zet nooit tokens, wachtwoorden of API-keys in bestanden of in je antwoord. Vraag me ze zelf in te voeren.
- Controleer eerst met `claude mcp list` en `ls ~/.claude` wat er al staat, zodat je niets dubbel of destructief doet.
- Doe niets wat IT-beleid van C&W kan schenden. Als een stap een admin nodig heeft, zet je hem op de handmatige checklist.

## Stap 1: Inventaris vragen
Vraag me om (of zoek in de map die ik noem) de volgende zaken uit mijn oude omgeving:
1. Exportmap met mijn C&W-skills: `cw-project-dossier`, `cw-offerte-intake`, `bonnen-overzicht-excel`, `rvs-longlist-miner` (SKILL.md + bijbehorende bestanden).
2. De Obsidian-vault (SJBrain) of alleen de map `Projects/CW/` en `Context/vault-rules.md`.
3. De URL van mijn vault-MCP (Relay op Railway). De token voer ik zelf in.
4. Mijn huidige `CLAUDE.md` en eventuele `settings.json`.
Toon me wat je gevonden hebt en wat ontbreekt, voordat je verdergaat.

## Stap 2: Skills installeren
- Kopieer de C&W-skills naar `~/.claude/skills/<naam>/`, met de mapstructuur intact.
- Controleer per skill dat `SKILL.md` een geldige frontmatter heeft (`name`, `description`).
- Laat me daarna met `/skills` zien dat ze geladen zijn.

## Stap 3: MCP-servers koppelen
- Vault-MCP: `claude mcp add --transport http cw-vault <URL> --scope user`. Laat mij de auth-header of token invoeren.
- Microsoft 365: voeg de Microsoft 365-connector toe voor mail, agenda, Teams en SharePoint van C&W. Dat is waarschijnlijk wat C&W gebruikt. Let op: de Google MCP-server (`bezzy-google-mcp`) alleen toevoegen als C&W Google Workspace gebruikt. Vraag het me eerst.
- Test elke server met één read-only aanroep (bijvoorbeeld `vault_folders` of mijn profiel) en meld het resultaat.

## Stap 4: Vault en kennis
- Controleer of `Projects/CW/` bereikbaar is via de vault-MCP.
- Maak, na mijn akkoord, ontbrekende mappen aan volgens de structuur in `Context/vault-rules.md`.
- Haal geen privé-mappen binnen.

## Stap 5: CLAUDE.md
Maak `~/.claude/CLAUDE.md` met:
- wie ik ben (rol bij C&W, werkafspraken: taal Nederlands, toon, formaat),
- waar de vault staat en welke map voor C&W is,
- welke skills er zijn en wanneer je ze gebruikt,
- de regel dat werk en privé gescheiden blijven.
Vraag me de ontbrekende feiten en verzin niets.

## Stap 6: Eindrapport en checklist
Geef een overzicht met: wat gelukt is, wat getest is, wat mislukt is. Geef daarna deze handmatige stappen, die jij niet kunt doen:
- [ ] In claude.ai (C&W-account): Settings → Connectors: goedkeuring van de custom connector bij de beheerder aanvragen.
- [ ] Skills uploaden in Settings → Capabilities, of de beheerder vragen ze org-breed uit te rollen.
- [ ] Memory: een samenvatting uit mijn oude account importeren (alleen C&W-relevante delen).
- [ ] Projecten met instructies opnieuw aanmaken in het C&W-account.
- [ ] GitHub koppelen en de repo `bezzy-google-mcp` toevoegen, indien nodig voor C&W.
- [ ] IT-beleid van C&W controleren op welke data in Claude mag.
