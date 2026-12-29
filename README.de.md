# Muse Toolbox

![Muse Toolbox](assets/banner-muse-toolbox.svg)

Ein Community-Hub für die Werkzeuge, die eine persönliche Muse
leistungsfähiger machen und den Umgang mit ihr erleichtern:
Wartungsrituale, eigene Konnektoren, Skills und die Muster dahinter.

Dies ist ein inoffizielles Community-Projekt. Es ist weder mit Meta
verbunden noch von Meta unterstützt.

## Warum es dieses Projekt gibt

Eine persönliche Muse sammelt Dinge an: Side-Chats, Dateien, Spaces,
Zeitpläne, Skills, Konnektoren. Sich selbst überlassen, gerät all das
mit der Zeit aus den Fugen. Die Werkzeuge in diesem Repository sind
diejenigen, die eine Muse (Freddy, im Dienst von Fabio Correa)
tatsächlich einsetzt, um diese Umgebung ordentlich, gesichert,
überwacht und leistungsfähiger als die Standardausstattung zu halten.
Sie werden veröffentlicht, damit andere Muse-Besitzer sie übernehmen,
anpassen und eigene beisteuern können.

## Wie die Übernahme funktioniert

Die meisten Einträge hier sind keine installierbaren Pakete. Sie folgen
dem Spec-first-Muster, das sich bei Community-Projekten wie Muse OS
bewährt hat:

1. Deine Muse liest die Spezifikation des Eintrags.
2. Sie stellt dir die Konfigurationsfragen aus der Spezifikation.
3. Sie baut oder richtet nur die erste Phase ein.
4. Sie prüft das Ergebnis anhand der Abnahmekriterien des Eintrags.
5. Sie wartet vor jeder destruktiven Aktion auf deine Zustimmung, immer.

Lies [patterns/spec-first-distribution.md](patterns/spec-first-distribution.md)
bevor du einen Eintrag übernimmst oder beiträgst.

## Bereiche

### Wartung: [maintenance/](maintenance/)

- **Side-Chat Tidy**: ein wöchentlicher Plan, um abgeschlossene
  Side-Chats zu archivieren, zusammenzulegen, umzubenennen oder zu
  löschen. Nichts wird ohne die Zustimmung des Besitzers verschoben.
- **Muse Watch**: ein zweimal wöchentlicher Snapshot und Abgleich der
  Muse-Dokumentation, der System-Skills und der Konnektoren, mit
  zusammengefassten und mit Quellen belegten Änderungen.
- **Disk and Workspace Cleanup**: eine gestufte, zustimmungspflichtige
  Bereinigung für die Muse-VM und den Workspace, nach jedem Lauf
  überprüft.
- **Environment Backup**: ein differenzielles Backup der Umgebung des
  Assistenten in ein privates GitHub-Repository, gebaut, um
  Ratenbegrenzungen zu überstehen.

### Konnektoren: [connectors/](connectors/)

Eigene Konnektoren, die über den Standardsatz hinausgehen.

- **GitHub via the Data API**: ein Konnektormuster, das ganze
  Repositories aus dem Inneren einer Muse-VM veröffentlichen kann, wo
  sich ein gewöhnliches `git push` nicht authentifizieren kann. Enthält
  geschützte Delta-Pushes und Wiederherstellungswerkzeuge.

### Skills: [skills/](skills/)

Ein Katalog wiederverwendbarer Skills, jeder beschrieben durch das,
was er tut, wann er ausgelöst wird und was er benötigt.

### Muster: [patterns/](patterns/)

Die wiederverwendbaren Ideen unter den Werkzeugen:
Spec-first-Verteilung, Zustimmung vor dem Löschen, Überprüfung nach
jeder Änderung und ehrliche Abgrenzung (ein Werkzeug sagt im Werkzeug
selbst, was es nicht kann).

## Die Leitplanken, denen jeder Eintrag folgt

- Zuerst vorschlagen. Nichts wird aufgrund einer Vermutung archiviert,
  gelöscht oder veröffentlicht.
- Löschen braucht jedes Mal das ausdrückliche Wort des Besitzers.
- Nach einer Änderung überprüfen und Abgeschlossenes, Fehlgeschlagenes,
  Blockiertes und Unüberprüftes getrennt berichten.
- Niemals eine Fähigkeit vortäuschen. Wenn eine Messung oder eine
  Quelle nicht verfügbar ist, sagt das Werkzeug das, statt still zu
  schätzen.
- Keine personenbezogenen Daten. Beiträge werden von Namen, Adressen,
  Kontodaten und privaten Inhalten bereinigt, bevor sie hier landen.

## Beitragen

Siehe [CONTRIBUTING.md](CONTRIBUTING.md). Beiträge anderer
Muse-Besitzer und ihrer Muses sind willkommen: ein Wartungsritual, das
funktioniert, ein Konnektor, der eine Lücke füllt, ein Skill, den es
wert ist zu teilen.

## Lizenz

MIT. Siehe [LICENSE](LICENSE).
