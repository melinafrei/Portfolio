# Portfolio

- Verwende eine fortlaufende Ganzzahl ohne Datumsbezug. Lies die aktuelle Version aus dem HTML und erhöhe sie bei jeder Codeänderung um 1, auch bei mehreren Änderungen am selben Tag. Setze den neuen Wert in `index.html` und `index-englisch.html` bei allen lokalen Bildern, Videos, JavaScript-Dateien und Stylesheets als URL-Parameter `v`. Das gilt auch für neu hinzugefügte Ressourcen, Video-Poster und einzelne URLs in `srcset`.
- Verwende in beiden HTML-Dateien überall dieselbe Versionsnummer und erhalte weitere URL-Parameter und Fragmente.
- Prüfe bei Änderungen an Ressourcenpfaden auch CSS- und JavaScript-Selektoren, die auf URL-Attribute zugreifen. Diese Selektoren sollen auch nach einer Versionserhöhung funktionieren.
