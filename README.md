# EixWerk

Konsolenprogramm für Linux (x86_64), das EterPack-Archive (`.eix`/`.epk`) mit LZ4 packt und entpackt.

## Installation

`EixWerk-x86_64.AppImage` herunterladen und ausführbar machen:

```
chmod +x EixWerk-x86_64.AppImage
```

## Benutzung

```
./EixWerk-x86_64.AppImage /pfad/zu/pack/root        # Ordner packen
./EixWerk-x86_64.AppImage /pfad/zu/pack/root.eix    # Archiv entpacken
./EixWerk-x86_64.AppImage /pfad/zu/pack/*.eix       # mehrere Archive entpacken
```

- **Packen:** Ordner angeben. `Ordner.eix` und `Ordner.epk` entstehen daneben.
- **Entpacken:** `.eix`-Datei angeben. Der Ordner mit dem Inhalt entsteht daneben.
- **Ohne Angabe** fragt das Programm nach einem Ordner oder einer `.eix`-Datei.

Vorhandenes wird nicht gelöscht: Ein altes Pack bleibt als `Ordner.eix.alt1` und `Ordner.epk.alt1` erhalten, geänderte Dateien beim Entpacken im Ordner `Ordner.alt1`.

| Option | Wirkung |
| --- | --- |
| `--help` | Hilfe anzeigen |
| `--screenshot BILD` | Ausgabe als PNG-Bild speichern statt anzeigen |

## Hinweis

Im Programm selbst steht noch der frühere Name „EterPack-Konsole (LZ4)“.
