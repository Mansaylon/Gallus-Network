<img src="Gallus-Network.svg" align="right" width="108" alt="Gallus-Network">

# Gallus-Network

**Netzwerkdiagnose und Langzeitüberwachung für Windows 10 und 11 (64 Bit)**

Warum bricht das Internet immer wieder ab? Gallus-Network prüft gleichzeitig den Router, ein externes Ziel und die Namensauflösung. Die Langzeitgrafik zeigt, wann die Verbindung gestört war und welche Prüfungen betroffen waren. Für den Internetanbieter oder Ihre Kunden können Sie die Ergebnisse als PDF dokumentieren.

[**Aktuelle Version herunterladen (MSI und ZIP)**](https://github.com/Mansaylon/Gallus-Network/releases/latest) · [Alle Versionen](https://github.com/Mansaylon/Gallus-Network/releases) · [Gallus-Freeware](https://eul.ch/gallus-freeware)

Kostenlos für private und gewerbliche Nutzung. Ohne Werbung, Tracking, Benutzerkonto oder Cloud-Pflicht. Entwickelt von der [EUL.CH GmbH](https://eul.ch/) in der Schweiz.

## Download und Installation

### Portable Version ohne Installation

Wählen Sie unter [Assets der aktuellen Version](https://github.com/Mansaylon/Gallus-Network/releases/latest) die Datei `Gallus-Network-x.y.z-portable.zip`. Entpacken Sie das Archiv vollständig und starten Sie `Gallus-Network.exe`. Die von GitHub automatisch erstellte Datei «Source code (zip)» enthält kein Programm.

Die portable und die installierte Version verwenden unter demselben Windows-Konto dieselben Einstellungen und Messdaten in `%LOCALAPPDATA%\Gallus-Network`. Beim Kopieren der ZIP auf einen USB-Stick bleiben diese Daten auf dem PC.

### Installation mit MSI

1. Öffnen Sie die [aktuelle Version](https://github.com/Mansaylon/Gallus-Network/releases/latest) und wählen Sie unter **Assets** die Datei `Gallus-Network-x.y.z-x64.msi`.
2. Schliessen Sie eine laufende Instanz von Gallus-Network. Öffnen Sie die MSI-Datei und bestätigen Sie die Windows-Abfrage mit Administratorrechten.
3. Starten Sie **Gallus-Network** über das Windows-Startmenü. **F1** öffnet die integrierte Hilfe mit Volltextsuche.

Beide Varianten enthalten die .NET-Laufzeit. Die Installation funktioniert offline. Programm und Hilfe sind auf **Deutsch, Englisch, Französisch und Italienisch** verfügbar.

Seit Version 0.20.0 prüft Gallus-Network beim Start auf GitHub, ob eine neue stabile Version verfügbar ist. Unter **Einstellungen → Aktualisierung** können Sie die automatische Prüfung ausschalten. **Über → Nach Updates suchen** bleibt jederzeit verfügbar. GitHub erhält Ihre IP-Adresse und die Programmversion. Es werden keine Messdaten übermittelt.

<details>
<summary>Wie prüfe ich die heruntergeladene Datei?</summary>

Das MSI ist derzeit nicht digital signiert. Windows kann deshalb eine Warnung anzeigen. Öffnen Sie PowerShell im Downloadordner und ersetzen Sie im passenden Befehl `x.y.z` durch die heruntergeladene Versionsnummer.

```powershell
Get-FileHash .\Gallus-Network-x.y.z-x64.msi -Algorithm SHA256
Get-FileHash .\Gallus-Network-x.y.z-portable.zip -Algorithm SHA256
```

Vergleichen Sie den vollständigen Hash mit der SHA-256-Prüfsumme der jeweiligen Datei auf der GitHub-Release-Seite. Bei einer Abweichung führen Sie die Datei nicht aus.

</details>

## Internetunterbrüche eingrenzen

Öffnen Sie **Monitoring**, wählen Sie die Ziele und das Prüfintervall und starten Sie die Überwachung. Lassen Sie das Programm während der Messung geöffnet. Vergleichen Sie anschliessend in der **Langzeitgrafik** die drei Messreihen zum Zeitpunkt des Unterbruchs.

| Beobachtung | Was Sie zuerst prüfen können |
| --- | --- |
| Bereits das lokale Gateway antwortet nicht. | WLAN-Signal, Netzwerkkabel und Router |
| Das Gateway antwortet, die externe IP-Adresse nicht. | Internetanschluss, Routing und Erreichbarkeit des externen Ziels |
| Beide IP-Ziele antworten, die DNS-Abfrage schlägt fehl. | DNS-Server und angefragten Namen mit einem zweiten DNS-Server vergleichen |

Einzelne Ziele können Ping-Anfragen blockieren. Ein fehlender Ping allein beweist deshalb keinen Ausfall des Internetanschlusses.

## Webseitenvorschau und Geschwindigkeitstest

Unter **Website** oder **Monitoring** öffnen Sie **Vorschau und Geschwindigkeit**. Für diese Funktion benötigen Sie Microsoft Edge. Wählen Sie Desktop, Tablet oder Smartphone und starten Sie den Test. Edge lädt die Seite samt JavaScript und Drittinhalten in einem temporären Profil. Die Ansicht simuliert die Bildschirmgrösse. Die Ladezeiten hängen von Ihrem Rechner und Ihrer Internetverbindung ab.

Das Wasserfalldiagramm zeigt die ersten 100 Anfragen. **F1** erklärt die Messwerte. Wiederholen Sie den Test mit derselben Adresse und Ansicht, um zwei Aufnahmen zu vergleichen. Sie können die aktuelle Aufnahme als PNG speichern oder in einen PDF-Bericht einfügen.

## Weitere Funktionen

| Bereich | Möglichkeiten |
| --- | --- |
| Diagnose | Antwortzeiten mit Ping messen, Routen mit Tracert und PathPing untersuchen, MTU und VPN prüfen |
| DNS und E-Mail | DNS-Einträge bei mehreren Servern vergleichen, eigene DNS-Server hinterlegen, SPF und DMARC prüfen |
| Lokales Netzwerk | Geräte im eigenen Netzwerk erfassen, Inventar und Netzwerkplan pflegen, WLAN-Signal beobachten |
| Webseiten und Zertifikate | Erreichbarkeit prüfen und rechtzeitig auf ablaufende Zertifikate aufmerksam werden |
| Berichte | Messungen nach Kunde und Standort ordnen, Berichte als PDF, HTML oder CSV exportieren |
| Werkzeuge | IPv4- und IPv6-Subnetze berechnen, Bandbreiten umrechnen und Geräte per Wake-on-LAN starten |

## Fragen, Fehler und Ideen

Im [Discord der Gallus-Freeware](https://discord.gg/g34QtyNpR) können Sie Fragen stellen, Fehler melden und Funktionen vorschlagen. Bei Fehlermeldungen helfen die Programmversion und die Schritte zum Nachstellen. Entfernen Sie vor dem Teilen von Berichten oder Bildschirmfotos vertrauliche Kunden- und Netzwerkdaten.

Ihnen gefällt das Programm? Mit einer [Spende über PayPal](https://www.paypal.com/donate/?hosted_button_id=JK2EXGQVEVXCQ) unterstützen Sie alle Gallus-Software-Projekte.

## Lizenz

Dieses Repository dient der Verteilung der veröffentlichten Programmversionen. Der Quellcode ist nicht enthalten. Die Bedingungen für Nutzung und Weitergabe finden Sie in der [Lizenz](LICENSE.txt). Die Hinweise zu Drittanbietern liegen dem Programm bei.
