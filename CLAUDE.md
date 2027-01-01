# Arbeitsregeln

- Nie direkt auf `main` arbeiten. Für jede Aufgabe einen Branch und einen Pull Request.
- **Merge** nur nach ausdrücklichem „merge“ des Besitzers. Ein Merge veröffentlicht nichts.
- **Release** nur auf ausdrückliches „release“ des Besitzers (Actions → Android-APK bauen → Run workflow).
  Erst dann entsteht eine neue APK, und die App bietet das Update an.
- Der Release-Text entsteht aus den Commit-Beschreibungen seit dem letzten Release. Darum kurz und verständlich
  auf Deutsch schreiben.
- Nichts Geheimes einchecken (Schlüssel, Keystores, Passwörter). Das Repo ist öffentlich.
