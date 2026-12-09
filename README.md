# BlindenAssistent – Updates

Hier liegen nur die **fertigen Versionen** des BlindenAssistent als Releases (ZIP-Dateien), kein Quellcode.

Der BlindenAssistent (ab Version 0.41) fragt beim Start hier nach der neuesten Version. Gibt es eine neuere,
sagt er „Update available.“ und bietet im Hauptmenü „Install Update“ an. Er lädt dann die ZIP aus den Releases
dieses Repositorys und prüft ihre SHA-256-Prüfsumme, bevor er sie installiert.

## Regeln für ein Release

- Tag `v<Version>`, zum Beispiel `v0.42` – gleich der Programmversion.
- Genau eine Datei `BlindenAssistent-<Version>-portabel.zip` mit dem Ordner `BlindenAssistent/` darin.
- Im Text des Releases: `SHA256: <Prüfsumme der ZIP>`.
- Kein „Pre-release“ und kein Entwurf, sonst wird es nicht angeboten.
- Erst veröffentlichen, wenn die Version getestet ist: Jeder Assistent bietet sie beim nächsten Start an.
