# Evolve Village — Wirkungsprinzipien (verschlüsselt)

Interaktives Audit der „Self-Organizing Village"-Idee rund um die Planetir-Bühne
(Evolve Festival, 27.–30. August). Der Inhalt ist **AES-256-GCM-verschlüsselt** und wird
**ausschließlich lokal im Browser** entsperrt (WebCrypto, PBKDF2-SHA256). Ohne Passwort
ist nichts lesbar — auch nicht im Quelltext.

## Öffnen — Variante A (am einfachsten, Browser)

1. Link öffnen: **https://noiion828-ui.github.io/evolve-village/**
2. Passwort eingeben → „Entsperren".

## Öffnen — Variante B (Terminal, z. B. am Freund-Rechner)

```bash
git clone https://github.com/noiion828-ui/evolve-village.git
cd evolve-village
# dann index.html im Browser öffnen:
xdg-open index.html      # Linux
open index.html          # macOS
start index.html         # Windows
```

Passwort eingeben → entsperrt. Funktioniert komplett offline (file://), kein Server nötig.

## Feedback geben

In jeder Sektion gibt es einen Button **„✦ Feedback & Gewichtung"** (Schutz-Kern:
Falsifikation statt Resonanz). Eingaben werden **lokal** gespeichert.

- **Speichern:** Button „💾 Speichern" (localStorage des jeweiligen Rechners).
- **Mitnehmen / zurückschicken:** Button **„⬇ Download Feedback"** → eine JSON-Datei.
  Diese Datei zurücksenden — sie enthält alle Bewertungen, Falsifikationen und Notizen.
- **Wieder laden:** „⬆ Laden" + die JSON-Datei.

> Hinweis: Über den GitHub-Link läuft alles über `https`; Speichern und Download
> funktionieren normal. Eine optionale Live-Engine-Anbindung (lokale Bridge) ist hier
> bewusst inaktiv und degradiert lautlos.

---
Erstellt mit dem SuperBrain · engine-belegt (NovaSphere + Gegenpol, Dialektik, Forer/Falsif/Divergenz, MRI).
