# Mitsubishi-Klimagerät mit externem Raumfühler in Home Assistant

Dieses Package übergibt die gemittelte Raumtemperatur an die lokale Mitsubishi-Integration. Der Sollwert kommt direkt aus einem HA-Helfer, ohne Temperatur-Offset. MELCloud Home bleibt ein unabhängiger, manueller Bedienweg. Es gibt keinen automatischen Cloud-Wechsel.

## Einrichten

1. Sichere die vorhandene HA-Konfiguration. Ermittle die Entitäten der Raumfühler und verwende ausschließlich °C. Die Vorlage ist für ein Gerät und eine einzelne Solltemperatur gedacht.
2. Richte in HACS das benutzerdefinierte Repository [pymitsubishi/homeassistant-mitsubishi](https://github.com/pymitsubishi/homeassistant-mitsubishi) als Integration ein. Wähle beim Download ausdrücklich Version **0.6.1** aus, nicht die neueste Version. Die Vorlage zielt auf diese Integration und ihre Bibliothek pymitsubishi 0.6.1. Starte HA neu, füge die Integration Mitsubishi hinzu und trage die lokale Adresse deines kompatiblen WLAN-Adapters ein. Die Integration verwaltet ihre Python-Abhängigkeiten; nichts manuell in HA nachinstallieren.
3. Ergänze bei Bedarf den vorhandenen Abschnitt homeassistant in configuration.yaml um packages: !include_dir_named packages. Keinen zweiten homeassistant-Abschnitt anlegen.
4. Kopiere [das Package](homeassistant/packages/klima_raum_a.yaml) nach /config/packages/. Ersetze climate.klima_raum_a überall durch deine lokale Klima-Entität und ändere die Fühlerliste an **beiden** Stellen im Template. Einen vorhandenen Urlaubsschalter kannst du nach Entfernen des Beispielhelfers verwenden. Deaktiviere konkurrierende Heiz-, Offset- oder Zeitplanregeln für dieses Gerät.
5. Prüfe die HA-Konfiguration und starte HA neu. Kontrolliere, dass sensor.raum_a_mittel plausible Werte liefert und zeigt, wenn kein Fühler verfügbar ist. Aktiviere erst dann in den Optionen der Mitsubishi-Integration die experimentellen Funktionen und wähle den Mittelwertsensor. Stelle Temperature Source auf Remote.
6. Nutze input_number.wunschtemp_raum_a als Sollwert. Prüfe am Gerät, ob ein plausibler Fühlerwert und ein neuer Sollwert übernommen werden. Prüfe auch das Verhalten: Gerät aus, Helfer ändern, Gerät muss aus bleiben; Urlaub ein, Helfer ändern, kein Sollwertbefehl. Schalte Urlaub danach wieder aus. Direktbedienung und der manuelle MELCloud-Ersatzweg sind separat zu prüfen.

## Verhalten und Grenzen

- Der Regler setzt nur Solltemperaturen in den Zuständen auto, heat und cool, nicht im Urlaub. Eine Betriebsart wird nicht gesetzt. Er rundet auf 0,5 °C und beachtet die gemeldeten Grenzen. Mit heat_cool und getrennten Zieltemperaturen ist das Beispiel nicht kompatibel.
- Änderungen an der Gerätetemperaturvorgabe werden nach einer kurzen Stabilitätsprüfung zum Wunschwert zurückgeführt; erkannte eigene Schreibvorgänge werden ausgefiltert. Bei einer manuellen Wahl desselben Wertes kann der Echo-Schutz die Synchronisierung unterdrücken. Bei einem Zielwert- oder Moduswechsel prüft eine Automation nach 90 Sekunden einmal nach; daraus folgt keine garantierte Zustellung.
- Wenn HA bzw. der Adapter ausfällt, darfst du bei Remote nicht davon ausgehen, dass der externe Messwert aktuell ist. Stelle bei unplausibler Regelung nach Möglichkeit auf Internal zurück und kontrolliere das am Gerät. Je nach Hardware und Integrationsversion kann das Verhalten bei Sensor- und Netzausfall abweichen.
- Lüfternachlauf, Lamellenschwenken, automatische Heiz-/Kühlmoduswahl und Cloud-Automation gehören nicht zu diesem Beispiel.
- Das Beispiel wurde statisch geprüft. Installation und physische Gerätefunktionen wurden bei der unabhängigen Prüfung nicht live getestet. Nutze die Prüfschritte mit deiner Hardware, bevor das Package dauerhaft regelt.

## Manueller Ersatzweg und Rückbau

Pausiere bei Bedarf die lokale Regelung (Urlaub ein oder die drei Package-Automationen deaktivieren). Wenn möglich, stelle Temperature Source auf **Internal** zurück. Bediene das Gerät anschließend manuell per Fernbedienung oder über die separat eingerichtete Mitsubishi-App bzw. [MELCloud Home](https://www.home-assistant.io/integrations/melcloud_home). Die Einstellung Internal ist wichtig, bevor du das Package und anschließend gegebenenfalls die lokale Integration entfernst. Prüfe danach die HA-Konfiguration erneut.
