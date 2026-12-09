# BlindenAssistent – Updates

Hier liegen nur die **fertigen Versionen** des BlindenAssistent als Releases (ZIP-Dateien), kein Quellcode.

Der BlindenAssistent (ab Version 0.41) fragt beim Start hier nach der neuesten Version. Gibt es eine neuere,
sagt er „Update available.“ und bietet im Hauptmenü „Install Update“ an. Er lädt dann die ZIP aus den Releases
dieses Repositorys und prüft ihre SHA-256-Prüfsumme, bevor er sie installiert.

## Automatisch veröffentlichen

- Zweig `release/v0.42` mit `BlindenAssistent-0.42-portabel.zip` (und optional `NEU.txt`) hochladen →
  die Action „Veroeffentlichen“ legt eine **Vorabversion** mit Prüfsumme an und löscht den Zweig.
  Papas Assistent sieht sie noch nicht, nur Test-PCs (Datei `%LOCALAPPDATA%\BlindenAssistent\Update\testversionen.txt`).
- Zweig `freigeben/v0.42` hochladen → die Action „Freigeben“ macht daraus eine normale Version.
  Ab dann bietet jeder Assistent das Update an.

## Regeln für ein Release

- Tag `v<Version>`, zum Beispiel `v0.42` – gleich der Programmversion.
- Genau eine Datei `BlindenAssistent-<Version>-portabel.zip` mit dem Ordner `BlindenAssistent/` darin.
- Im Text des Releases: `SHA256: <Prüfsumme der ZIP>`.
- Kein „Pre-release“ und kein Entwurf, sonst wird es nicht angeboten.
- Erst veröffentlichen, wenn die Version getestet ist: Jeder Assistent bietet sie beim nächsten Start an.
