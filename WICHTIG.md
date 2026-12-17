# WICHTIG – Silesmon

Diese Datei liest jeder Claude-Account **vor jeder Arbeit** an Silesmon – und trägt danach unter „Zuletzt gemacht“ ein, was er gemacht hat.

## Regeln für BEIDE Claude-Accounts (gilt für alle Spiele von Erdal / GitHub „Silescrow“)
Erdal arbeitet gleichzeitig mit **zwei Claude-Pro-Accounts** an seinen Spielen. Ihr arbeitet zusammen – diese Datei ist euer gemeinsames Gedächtnis. Mit Erdal immer **Deutsch** reden.

**Aufbau – jedes Spiel hat genau zwei Repos:**
- **Spiel-Repo** (Name + „Github“, z. B. SilesmonGithub): Version zum Spielen über GitHub Pages `https://silescrow.github.io/[Repo-Name]/`, nur die nötigen Spieldateien, Hauptdatei immer `index.html`.
- **Backup-Repo** (nur der Name, z. B. Silesmon): alle Dateien in **denselben 10 Ordnern bei JEDEM Spiel** (leere Ordner mit LIESMICH.md „noch leer“; Besonderes in Unterordnern; Namen mit Punkt, Leerzeichen, echten Umlauten; Dateinamen mit Leerzeichen statt Unterstrichen):
  `01. Hauptmenü und App` · `02. Spielplan und Texte` · `03. 3D Modelle` · `04. Figuren` · `05. Bilder und Grafiken` · `06. Icons und Symbole` · `07. Musik` · `08. Geräusche und Stimmen` · `09. Alt und Reserve` · `10. Alle Versionen` (**nur die neueste Version** – neue hochladen, die vorige dort löschen). Dazu README.md mit Übersicht und Spielplan in `02.`
- **PC-Fassung** (nur Siles Empire): liegt seit 17.12.2026 **im Spiel-Repo SilesEmpireGithub, Ordner `PC-Fassung/`** (das Repo SilesEmpireDesktop gibt es nicht mehr). GitHub baut bei **jeder Spiel-Änderung automatisch** den Windows-Installer (`.github/workflows/pc-fassung.yml`, Releases) – **immer dieselbe Version wie das Spiel** (VER in index.html), nichts extra eintragen. Original-Modelle kommen 1:1 aus dem Backup (`PC-Fassung/hd_map.txt`). Unter Releases liegt nur das neueste. Online spielen PC und Handy zusammen, wenn die Version gleich ist.

**Spiele:** Siles Empire (SilesEmpireGithub + Siles-Empire) · Silesmon (SilesmonGithub + Silesmon) · Silescrow Cup (SilescrowCupGithub + Silescrow-Cup) · Siles Island (SilesIslandGithub + Siles-Island). **Spiele nie mischen.**

**Arbeitsweise:**
1. Vor jeder Änderung den **neuesten Stand aller Repos des Spiels holen**, diese Datei lesen und die aktuelle Version prüfen. **Nichts überschreiben, nichts löschen, kein Force-Push.** (Einzige Ausnahme: die vorige Version in „10. Alle Versionen“.)
2. Hat sich kurz vorher etwas geändert (vom anderen Account), **Erdal zuerst Bescheid geben**, was neu ist.
3. Bei jedem Update die **Version einen Schritt erhöhen** (Siles Empire und Siles Island in 0,1-Schritten, Silesmon und Silescrow Cup in 0,01-Schritten – die aktuelle Version steht unten).
4. Bei jedem Update **beide Repos** aktualisieren: Spiel im Spiel-Repo, Backup im Backup-Repo (neue Version in „10. Alle Versionen“ hochladen und die vorige dort löschen, README und Spielplan anpassen).
5. **Nach jeder Arbeit unten bei „Zuletzt gemacht“ eintragen** (Datum, Uhrzeit, Version, was geändert wurde, was als Nächstes kommt) – in BEIDEN Repos des Spiels die gleiche WICHTIG.md.
6. Ein neues Spiel bekommt von Anfang an genau diesen Aufbau.

---

## Entwicklungsstand Silesmon (Stand 17.12.2026)
**Aktuelle Version: V1.36 · nächste: V1.37** (Schritte +0.01) · Spiel: https://silescrow.github.io/SilesmonGithub/

Mobiles 3D-Browser-Spiel (Three.js, eine HTML-Datei): Monster zähmen und kämpfen, Vorbild Pokémon. Held **Siles**, sein bester Freund ist der Adler **Brisko**.

**Schon im Spiel:**
- Hauptmenü hochkant mit Cover, Logo und Musik; Spiel nur quer; Joystick links, Knöpfe rechts; Vollbild beim ersten Tipp.
- Bergdorf **Wiesengrund** in 3D (15 Fachwerkhäuser im Bilderbuchstil, Straßen, Laternen, Brunnen, Schneeberge, Himmel), Tutorial mit Zielanzeige, Gespräche mit Sprechblasen, Geräusche, Spielstand speichern.
- Wald mit echten Baummodellen (sparsam für flüssige FPS), **Rettung von Brisko** im Wald, Krankenstation mit Heilerin.
- Wilde Tiere, **Kampfsystem** (rundenbasiert), Herausforderin **Rina**, **Silpods**, Team, Fliegen.
- Brisko als echtes 3D-Modell mit Skelett (Baby und erwachsen); Siles als 3D-Figur (Meshy, Gehen/Rennen).

**Beschlossen / als Nächstes** (siehe Backup `06. Texte/Spielplan.md`):
- 10 Tiere (Glutli, Rubbo, Wellino, Azuri, Sprossi, Mooshi, Flaumi, Brisko, Kristo, Schuppo), jedes mit eigener Spezialattacke; nur ein Begleiter läuft mit, der Rest im Silpod; höchstens 10 Tiere.
- Gegner heißen nicht „Trainer“ (Wanderer, besondere: Hüter), mit Hütten außerhalb des Dorfs; kein Kampf gegen Baby-Tiere.
- Brisko wächst und lernt Fliegen durch Kämpfe; später Städte mit Krankenhäusern.
- ⚠️ `Spielplan.md` im Backup ist noch auf dem Stand **V1.19** – beim nächsten Update auf V1.36+ nachziehen.

## Zuletzt gemacht (neueste oben)
- **17.12.2026, 19:20 – Regel angepasst:** Jedes Spiel hat genau 2 Repos. Die PC-Fassung von Siles Empire liegt jetzt im Spiel-Repo SilesEmpireGithub (Ordner PC-Fassung/), SilesEmpireDesktop gibt es nicht mehr. An diesem Spiel nichts geändert.
- **17.12.2026, 12:45 – Aufgeräumt bei allen Spielen (Wunsch von Erdal):** Bei Silesmon war nichts doppelt oder unnötig, hier wurde nichts gelöscht. Gelöscht wurde nur bei Siles Empire (alte Bäume, alte Earth-Empire-Bilder, 6 doppelte Bilder, alte Versionen), Silescrow Cup (alte App-Icons, 1 doppeltes Bild) und Siles Island (3 doppelte Bilder) – Details in deren WICHTIG.md.
- **17.12.2026, 12:35 – „10. Alle Versionen“: nur noch die neueste Version** (Wunsch von Erdal: weniger Dateien, die letzte Version ist die wichtigste). Regel bei allen Spielen angepasst: neue Version hochladen, die vorige dort löschen.
- **17.12.2026, 12:30 – Backup auf die einheitlichen 10 Ordner umgestellt** (bei allen Spielen gleich: 01. Hauptmenü und App · 02. Spielplan und Texte · 03. 3D Modelle · 04. Figuren · 05. Bilder und Grafiken · 06. Icons und Symbole · 07. Musik · 08. Geräusche und Stimmen · 09. Alt und Reserve · 10. Alle Versionen). Dateien nur verschoben (und einige Namen mit echten Umlauten), nichts gelöscht; README-Ordnertabelle neu. Am Spiel nichts geändert.
- **17.12.2026** – WICHTIG.md angelegt (gemeinsame Regeln für beide Accounts). Am Spiel nichts geändert.
- **15.12.2026** – Backup neu sortiert: 10 Ordner mit Punkt, Leerzeichen, Umlauten (z. B. „01. Hauptmenü“), Dateinamen mit Leerzeichen; in „10. Alle Versionen“ nur SILESMON V1.36; alter Verlauf zusammengefasst. Spiel nicht geändert.
- **19.11.2026 – V1.36:** Brisko als echtes 3D-Modell (Baby und erwachsen, mit Skelett).
- 19.11.2026 – V1.35: Wald, Brisko-Rettung, wilde Tiere, Kampfsystem, Herausforderin Rina, Silpods, Team, Fliegen.
- 19.11.2026 – V1.32–V1.34: Wald sparsamer, nur noch echte Baummodelle.
