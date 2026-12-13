# Community-Themen für 2FA

**[Designs online ausprobieren](https://2fa-themes.pages.dev/)**

Dieses öffentliche Repository sammelt Designs aus der [2FA](https://github.com/wuzf/2fa)-Community. Wer ein Design erstellt, reicht das vollständige Paket per Pull Request (PR) ein. Sobald das Projektteam den PR geprüft und zusammengeführt hat, lässt sich das Design in allen 2FA-Versionen mit Community-Katalog direkt auswählen.

<!-- README_LANGUAGE_NAV_START -->

[English](../../README.md) · [简体中文](../zh-CN/README.md) · [繁體中文](../zh-TW/README.md) · [日本語](../ja/README.md) · [한국어](../ko/README.md) ·
**[Deutsch](README.md)** · [Français](../fr/README.md) · [Español](../es/README.md) · [Português (Brasil)](../pt-BR/README.md) · [Italiano](../it/README.md) ·
[Русский](../ru/README.md) · [Türkçe](../tr/README.md) · [Bahasa Indonesia](../id/README.md) · [Tiếng Việt](../vi/README.md) · [ไทย](../th/README.md)

<!-- README_LANGUAGE_NAV_END -->

Die Pakete liegen in diesem Repository. Als Quellenangabe kann ein Link zum eigenen Repository ergänzt werden. Wird dieses später gelöscht, umbenannt, auf privat gestellt oder nicht mehr gepflegt, bleiben bereits aufgenommene Designs hier erhalten. Auch bereits installierte Designs sind davon nicht betroffen.

## Designs verwenden

Öffne in 2FA **Einstellungen → Darstellung und Designs → Designs → Community-Themen**. Wähle ein Design aus, prüfe die Vorschau und wende es an. Dafür brauchst du mindestens 2FA 2.0.0. Aktualisiere ältere Versionen zuerst. Falls der Katalog vorübergehend nicht erreichbar ist, lade `themes/<manifest.id>/2fa-theme.zip` herunter und importiere die Datei unter **Darstellung und Designs**.

Eigene Designs kannst du aus einer Datei oder über die URL deines Repositorys importieren, ohne sie im Katalog zu veröffentlichen.

Als Ausgangspunkt für ein eigenes Design dient die Vorlage [wuzf/2fa-theme-template](https://github.com/wuzf/2fa-theme-template). Die Formate und Schnittstellen sind im Hauptprojekt unter [Eigene Designs](https://github.com/wuzf/2fa/blob/main/docs/THEMES.md) und [Designs für das gesamte Frontend und SDK](https://github.com/wuzf/2fa/blob/main/docs/THEME_APP_SDK.md) auf Chinesisch dokumentiert.

## Designs einreichen und aktualisieren

Die einzelnen Schritte findest du im [Leitfaden für Beiträge](../../CONTRIBUTING.md) (auf Chinesisch). Jedes Designverzeichnis enthält nur die Dateien der aktuellen Version.

```text
themes/<manifest.id>/
├── 2fa-theme.zip   Vollständiges, installierbares Designpaket
├── theme.json      Lizenzkennung und optional die URL des Quell-Repositorys
└── LICENSE         Vollständiger Text der ursprünglichen Lizenz
```

Ersetze bei einem Update die ZIP-Datei im selben Verzeichnis und erstelle `catalog.json` neu. Lege keine nach Versionen benannten Verzeichnisse an. Füge auch keine alten ZIP-Dateien, Submodule oder Git-LFS-Zeiger hinzu. Das Projektteam nutzt den Git-Verlauf zur Prüfung. Im Katalog der App erscheint nur die aktuelle Version.

Name, Autor, Beschreibung, Version, Paket-ID, Größe und SHA-256-Hash in `catalog.json` werden aus der jeweiligen ZIP-Datei ermittelt. Die App lädt Pakete aus diesem Repository. Sie greift weder auf das in den Metadaten angegebene Repository zu noch führt sie Build-Skripte der Beitragenden auf dem Server aus.

## Repository prüfen

Führe die folgenden Befehle mit Node.js 22 oder neuer aus.

```sh
npm ci --ignore-scripts
npm run catalog
npm run check
npm test
```

Die CI startet mit `pull_request_target` den Workflow des Zielbranches. Das Prüfprogramm und seine Abhängigkeiten stammen aus dem exakten Basis-Commit des PR. Die CI checkt den eingereichten Branch nur als Datenquelle aus. Das Prüfprogramm vergleicht jede Datei mit dem vertrauenswürdigen Verzeichnisbaum des Basis-Commits. Ein regulärer Design-PR darf nur `themes/**` und `catalog.json` ändern. Wer Workflows, Prüfprogramm, Tests, Abhängigkeitslisten, Dokumentation oder andere Dateien hinzufügt, ändert oder löscht, besteht die Prüfung nicht. Verknüpfungen und mitgelieferte `node_modules` werden ebenfalls abgelehnt. Die `.gitignore` des eingereichten Branches hat keinen Einfluss auf den Prüfumfang.

Das Prüfprogramm kontrolliert außerdem Dateiformate, Ressourcenlisten, Hashwerte, die Übereinstimmung von Verzeichnisname und Design-ID, Lizenzen und die Konsistenz des Katalogs. Der Workflow hat nur die Berechtigung `contents: read`. Er liest keine Secrets, führt weder JavaScript noch Installationsskripte aus dem eingereichten Branch aus, installiert keine Abhängigkeiten aus dem Repository der Beitragenden und führt PRs nicht automatisch zusammen. Das Projektteam prüft weiterhin Funktion, Aussehen, Nutzungsrechte an Inhalten Dritter und das Verhalten zur Laufzeit.

Der Code der Werkzeuge in diesem Repository steht unter der [MIT](../../LICENSE)-Lizenz. Für jedes Design gilt die Lizenz in seinem Verzeichnis und Paket. Schriftarten, Bilder und andere Inhalte Dritter behalten ihre ursprünglichen Lizenzen.
