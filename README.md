# javagen

Kommandozeilenwerkzeug zum Erzeugen und Ändern von Java-Quelltext. Es spart einer KI Token, weil sie kurze
Beschreibungen und Änderungslisten schreibt statt ganzer Dateien.

Befehle:

- `javagen edit [--root <Ordner>] [--allow <Ordner>]… [--dry-run] <Liste>`: wendet eine Änderungsliste an
- `javagen java [--root <Ordner>] [--check] [--dry-run] [--übernehme]`: erzeugt Java aus den `.gen`-Beschreibungen
  unter `<root>/src/main/resources/generatorFiles`
- `javagen cases [--root <Ordner>] <Java-Datei>`: ergänzt hinter `// javagen:cases <Interface>` die fehlenden Fälle
- `javagen beschreibe [--root <Ordner>] --ziel <Ordner> (--liste <Datei> | <Java-Datei>…)`: schreibt die
  Beschreibung vorhandener Java-Dateien

Herkunft: Das Werkzeug entstand als `ippgen` im Repository `ippLang/CompilerInfrastructure` (Teilprojekt
`generator/`, Stand `ipp-reference` `fe3eea1`). Die Entwürfe, auf die Kommentare als „Entwurf …“ verweisen, liegen
dort unter `docs/superpowers/specs/`. Einige Kurznamen (`spec`, `q`, `plan`, `design`) zeigen noch auf Dateien des
Compilers.

## Bauen und testen

```
./gradlew test
./gradlew installDist     # Startskript: build/install/javagen/bin/javagen (bzw. javagen.bat)
```

Braucht ein JDK mit dem Modul `jdk.compiler` (keine reine JRE). Getestet mit JDK 21.

## Git-Hooks

Nach dem Klonen einmal ausführen:

```
./gradlew setupGitHooks --console=plain
```

Der Task setzt das lokale `core.hooksPath` auf den eigenen Hook-Ordner des Klons, damit keine globalen Hooks
laufen. Danach installiert er die gewählten Prüfungen (`branch-guard`, `push-guard`, `stray-files`,
`secret-scan`). Er fragt vor jeder Änderung. Mit `-Pyes` beantwortet er alle Fragen mit „y“. Details stehen in
`gradle/git-hooks.gradle`.
