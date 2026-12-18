# ZimNova

**Lokaler `.zim`-Viewer mit KI** – ruhig lesen, blitzschnell durchsuchen und Fragen mit Quellen beantworten. Auch dann, wenn das Internet weg ist.

[Webseite](https://jackoneill199.github.io/zimnova-app/) · [Alle Releases](https://github.com/JackONeill199/zimnova-app/releases) · [Neueste Version herunterladen](https://github.com/JackONeill199/zimnova-app/releases/latest)

![ZimNova Startseite](docs/assets/home.png)

Dieses Repository enthält nur die fertigen Programme (Releases), Screenshots und die Webseite. Der Quellcode ist privat.

## Download

Die Pakete liegen unter [Releases](https://github.com/JackONeill199/zimnova-app/releases/latest). Es werden weder Python noch Node.js gebraucht.

| Paket | Größe | Beschreibung |
| --- | --- | --- |
| [ZimNova-Setup-1.0.0.exe](https://github.com/JackONeill199/zimnova-app/releases/download/v1.0.0/ZimNova-Setup-1.0.0.exe) | 43,7 MB | **Installer (empfohlen):** herunterladen, doppelklicken, fertig. Keine Administratorrechte nötig. Startmenü-Eintrag und optionales Desktop-Symbol. |
| [ZimNova-1.0.0-windows-portable.zip](https://github.com/JackONeill199/zimnova-app/releases/download/v1.0.0/ZimNova-1.0.0-windows-portable.zip) | 58,0 MB | **Portable:** entpacken und `ZimNova.exe` in `ZimNova\` starten. Ohne Installation; die Daten liegen im Unterordner `data\` neben der Exe. |

**Voraussetzungen:** Windows 10/11 (64 Bit). Für das Desktop-Fenster wird die WebView2-Runtime gebraucht (auf aktuellen Windows-Systemen vorhanden); klappt das Fenster nicht, öffnet ZimNova die Oberfläche im Standardbrowser. Linux und macOS laufen weiterhin aus dem Quellcode mit `./start.sh`.

Zum Start ist die kleine Beispiel-Sammlung **OWASP Top 10** dabei. Große Bibliotheken wie Wikipedia gibt es kostenlos auf [library.kiwix.org](https://library.kiwix.org) – die ZIM-Dateien bleiben an ihrem Ort und werden nicht kopiert.

## Funktionen

- **Bibliothek**: ZIM-Dateien per Dateiauswahl, Ordner-Scan oder Pfad hinzufügen.
- **Suche**: Volltext über alle Quellen oder nur eine, dazu Titelsuche und Vorschläge beim Tippen. Quellen ohne Volltextindex werden über Titel durchsucht.
- **Lesen**: bereinigte Artikel auf warmem Papier, mit Inhaltsverzeichnis, Lesefortschritt, internen Links und Zurück-Verlauf.
- **KI-Assistent**: durchsucht die passenden Artikel, wählt Textstellen aus und antwortet als Stream mit nummerierten Belegen. Jeder Beleg führt zur Quelle, jede Quelle öffnet den Artikel.
  - **Quellen**-Modus: antwortet nur anhand deiner Bibliothek. Gibt es keinen Treffer, sagt er das und nennt Tipps.
  - **Allgemein**-Modus: das Modell darf auch eigenes Wissen nutzen.
  - **Zusammenfassen**: Artikel in Kernpunkten zusammenfassen.
- **Offline**: Lesen und Suchen brauchen nie Internet. Nur der OpenRouter-Anbieter braucht eine Verbindung.
- **Datenschutz**: Kein Konto, keine Telemetrie. API-Schlüssel werden nur lokal gespeichert und nie an die Oberfläche zurückgegeben.
- **Design**: helles Papier-Design als Standard, alternativ dunkel oder wie das System; passt sich an schmale Fenster und Tablets an.

## Screenshots

| Suche über alle Quellen | Lesen auf Papier |
| --- | --- |
| ![Volltextsuche mit Trefferliste und Vorschau-Ausschnitten](docs/assets/search.png) | ![Artikelansicht mit Inhaltsverzeichnis und Lesezeit](docs/assets/reader.png) |

| KI-Assistent mit Artikelbezug | Mobile Ansicht |
| --- | --- |
| ![KI-Panel mit Quellenmodus und Artikel-Kontext](docs/assets/ai.png) | ![ZimNova auf schmalem Bildschirm](docs/assets/home-mobile.png) |

## KI einrichten

Die KI ist optional – ohne Modell bleibt Lesen und Suchen voll nutzbar. In den Einstellungen unter **KI-Assistent** wählst du Anbieter und Modell; mit **Modelle laden** prüfst du die Verbindung.

| Anbieter | Standardadresse | Hinweis |
| --- | --- | --- |
| **LM Studio / Bionic** | `http://127.0.0.1:1234/v1` | Lokal. In LM Studio unter *Developer* den Server starten und ein Modell laden. |
| **Ollama** | `http://127.0.0.1:11434/v1` | Lokal. `ollama serve` starten, z. B. `ollama pull qwen2.5:7b`. |
| **llama.cpp** | `http://127.0.0.1:8080/v1` | Lokal. `llama-server -m modell.gguf --port 8080`. |
| **OpenRouter** | `https://openrouter.ai/api/v1` | Braucht Internet und einen API-Schlüssel von [openrouter.ai/keys](https://openrouter.ai/keys). |
| **Eigene OpenAI-API** | `http://127.0.0.1:8000/v1` | Jeder OpenAI-kompatible Server (vLLM, LiteLLM, Gateways …). |

## Wo liegen meine Daten?

| Startart | Speicherort |
| --- | --- |
| Installer | `%LOCALAPPDATA%\ZimNova` (bleibt bei Updates und Deinstallation erhalten) |
| Portable ZIP | `data\` neben `ZimNova.exe` |
| Quellcode | `data\` im Projektordner |

Darin liegen `library.json` (Liste deiner Quellen mit Pfaden) und `settings.json` (Anbieter, Modell, API-Schlüssel, Design). Zum Zurücksetzen genügt es, diesen Ordner zu löschen – die ZIM-Dateien selbst bleiben unberührt. Über die Umgebungsvariable `ZIMNOVA_DATA_DIR` lässt sich ein anderer Ordner festlegen.

## Hinweise

- Der Installer ist nicht signiert; Windows SmartScreen kann beim ersten Start nachfragen.
- ZIM-Dateien, die ihre Inhalte komplett per JavaScript aufbauen, können nicht als Artikel dargestellt werden. ZimNova erkennt das und zeigt einen Hinweis.
- ZimNova nutzt [libzim](https://github.com/openzim/python-libzim) und [pywebview](https://pywebview.flowrl.com/).
- Fehler oder Wünsche gern über [Issues](https://github.com/JackONeill199/zimnova-app/issues) melden.
