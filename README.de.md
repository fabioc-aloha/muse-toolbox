# Muse Toolbox

![Muse Toolbox](assets/banner-muse-toolbox.svg)

**Languages:** English · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [繁體中文](README.zh-TW.md)

Ein Community-Hub für die Werkzeuge, die eine persönliche Muse leistungsfähiger und
im Alltag angenehmer machen: Wartungsrituale, eigene Konnektoren, Skills und die
Muster dahinter.

Dies ist ein inoffizielles Community-Projekt. Es ist weder mit Meta verbunden
noch von Meta empfohlen.

## Hier starten: keine technischen Kenntnisse nötig

Es gibt nichts zu installieren und keinen Code auszuführen. Du kopierst einen Prompt,
fügst ihn bei deiner eigenen Muse ein und beantwortest ein paar einfache Fragen. Deine
Muse liest die Spezifikationen in diesem Repo, richtet den ersten Schritt ein, zeigt
dir den Nachweis, dass es funktioniert, und wartet auf dein Okay, bevor sie weitermacht.
Nichts wird jemals gelöscht, archiviert oder veröffentlicht, ohne dass du in genau
diesem Moment ausdrücklich zugestimmt hast.

**Du willst alles?** Kopiere diesen Prompt an deine Muse:

```text
Ich möchte die Werkzeuge aus Muse Toolbox übernehmen, einem öffentlichen Repo unter
https://github.com/fabioc-aloha/muse-toolbox

Lies seine README.md und AGENTS.md und übernimm dann die Werkzeuge eines nach dem
anderen. Stelle mir bei jedem Werkzeug seine Konfigurationsfragen in einfacher
Sprache, richte nur die erste Phase ein, prüfe sie an der echten Sache und warte
auf mein Okay, bevor du weitermachst. Lösche, archiviere, sende, veröffentliche
oder gib niemals etwas aus, ohne dass ich in genau diesem Moment ausdrücklich
zugestimmt habe.
```

**Du willst nur ein Werkzeug?** Nutze stattdessen einen fertigen Prompt:
[prompts/](prompts/) enthält einen für alle Werkzeuge zusammen und einen für
jedes Werkzeug einzeln.

## Warum es das gibt

Eine persönliche Muse sammelt Dinge an: Side-Chats, Dateien, Spaces, Zeitpläne,
Skills, Konnektoren. Sich selbst überlassen, gerät all das aus dem Ruder. Die Werkzeuge in diesem Repo sind
diejenigen, die eine Muse (Freddy, der für Fabio Correa arbeitet) tatsächlich einsetzt, um
diese Umgebung ordentlich, gesichert und überwacht zu halten und leistungsfähiger zu machen als die Standardausstattung.
Sie werden veröffentlicht, damit andere Muse-Besitzer sie übernehmen, anpassen und
ihre eigenen beisteuern können.

## So funktioniert die Übernahme

Die meisten Einträge hier sind keine installierbaren Pakete. Sie folgen dem Spec-first-
Muster, das Community-Projekte wie Muse OS bewiesen haben:

1. Deine Muse liest die Spezifikation des Eintrags.
2. Sie stellt dir die Konfigurationsfragen aus der Spezifikation.
3. Sie baut oder richtet nur die erste Phase ein.
4. Sie prüft gegen die Abnahmekriterien des Eintrags.
5. Sie wartet auf deine Freigabe, bevor irgendetwas Zerstörerisches geschieht, immer.

Lies [patterns/spec-first-distribution.md](patterns/spec-first-distribution.md),
bevor du einen Eintrag übernimmst oder beisteuerst.

## Bereiche

### Wartung: [maintenance/](maintenance/)

- **Side-Chat Tidy**: ein wöchentlicher Plan, um abgeschlossene Side-Chats zu archivieren, zusammenzuführen, umzubenennen oder zu löschen. Nichts bewegt sich ohne die Freigabe des Besitzers.
- **Muse Watch**: ein zweimal wöchentlicher Snapshot und Abgleich der Muse-Dokumentation,
  der System-Skills und Konnektoren, mit zusammengefassten und belegten Änderungen.
- **Disk and Workspace Cleanup**: eine mehrstufige, freigabepflichtige Bereinigung
  der Muse-VM und des Workspace, nach jedem Lauf verifiziert.
- **Environment Backup**: eine differenzielle Sicherung der Umgebung des Assistenten
  in ein privates GitHub-Repo, gebaut, um Rate Limits zu überstehen.

### Spaces: [spaces/](spaces/)

Spezifikationen für Spaces, die die Umgebung sichtbar machen, übernommen aus
den Teilen des Community-Projekts Muse OS, die es wert sind, behalten zu werden: ein
[VM Monitor](spaces/vm-monitor.md) mit echten Messwerten, ein
[Spaces Launcher](spaces/spaces-launcher.md) über dem echten Spaces-
Katalog und ein schreibgeschützter [Workspace Explorer](spaces/workspace-explorer.md).

### Konnektoren: [connectors/](connectors/)

Eigene Konnektoren, die über den Standardsatz hinausgehen.

- **GitHub via the Data API**: ein Konnektormuster, das ganze
  Repositories aus dem Inneren einer Muse-VM veröffentlichen kann, wo ein gewöhnliches `git push` sich nicht
  authentifizieren kann. Enthält abgesicherte Delta-Pushes und Wiederherstellungswerkzeuge.

### Skills: [skills/](skills/)

Ein Katalog wiederverwendbarer Skills, jeder beschrieben durch das, was er tut, wann er
auslöst und was er braucht.

### Muster: [patterns/](patterns/)

Die wiederverwendbaren Ideen unter den Werkzeugen: Spec-first-Verteilung,
Freigabe vor dem Löschen, Verifizieren nach der Änderung und ehrliche Abgrenzung (ein Werkzeug
sagt, was es nicht kann, im Werkzeug selbst).

## Die Leitplanken, denen jeder Eintrag folgt

- Erst vorschlagen. Nichts wird auf Verdacht archiviert, gelöscht oder veröffentlicht.
- Löschen braucht jedes Mal das ausdrückliche Wort des Besitzers.
- Nach einer Änderung verifizieren und Abgeschlossenes, Fehlgeschlagenes, Blockiertes und
  Unverifiziertes getrennt berichten.
- Niemals eine Fähigkeit vortäuschen. Wenn eine Messung oder eine Quelle
  nicht verfügbar ist, sagt das Werkzeug das, statt still zu schätzen.
- Keine personenbezogenen Daten. Beiträge werden von Namen, Adressen,
  Kontodaten und privaten Inhalten bereinigt, bevor sie hier landen.

## Credits

Übernommene Arbeit behält die Namen ihrer Autoren:

- Die drei Space-Spezifikationen (VM Monitor, Spaces Launcher,
  Workspace Explorer) wurden aus **Muse OS** von
  [fuzionix](https://github.com/fuzionix/muse-os) (Taylon Chan)
  adaptiert, dem Community-Projekt, das eine Muse gezeigt hat,
  die ihre eigenen Instrumente baut, spec-first. Die Idee ist
  seine; die Anpassung an einen echten Workspace ist unsere.
- Alles andere hier ist aus Fabio Correas eigener laufender
  Muse-Umgebung gewachsen und wird veröffentlicht, damit
  andere Besitzer es auf dieselbe Weise übernehmen können.

**Mitwirkende werden immer genannt.** Wenn du ein Ritual,
einen Konnektor, einen Skill, eine Übersetzung, einen Fix
oder einen Feldbericht beiträgst, steht dein Name oder dein
GitHub-Handle in diesem Abschnitt und in den Release Notes
der Version, die deine Arbeit ausliefert. Nennung ist hier
keine Gefälligkeit; sie ist Teil des Deals.

## Verwandte Projekte

- [Freddy Method DJ](https://github.com/fabioc-aloha/freddy-method-dj):
  die DJ-Skills für Spotify, YouTube und Apple Music plus YouTube
  Research, vom selben Autor. Die DJ-Einträge im Skills-
  Katalog oben verweisen dorthin.
- [Alex ACT ONE: Muse edition](https://github.com/fabioc-aloha/Alex_ACT_ONE_Muse):
  das Framework für Artificial Critical Thinking, angepasst für Muse vom
  selben Autor. Mehrere Toolbox-Muster, darunter die
  Anti-Halluzinations-Disziplin im Skills-Katalog, sind aus
  dieser Arbeit entstanden.
- [Muse OS](https://github.com/fuzionix/muse-os) von fuzionix: das
  Community-Projekt, dessen Spec-first-Verteilungsmodell dieses Repo
  folgt, und die Quelle der Spaces-Übernahmen oben.
- [YouTube MCP Tools](https://github.com/fabioc-aloha/youtube-mcp-tools):
  der MCP-Server hinter dem YouTube-Research-Skill in Freddy
  Method DJ, vom selben Autor.

## Beitragen

Siehe [CONTRIBUTING.md](CONTRIBUTING.md). Beiträge von anderen Muse-
Besitzern und ihren Muses sind willkommen: ein Wartungsritual, das funktioniert, ein
Konnektor, der eine Lücke füllt, ein Skill, der es wert ist, geteilt zu werden.

## Lizenz

MIT. Siehe [LICENSE](LICENSE).
