# Randbedingungen & offene Punkte

Diese Seite fasst Randbedingungen der Schnittstelle sowie die Punkte zusammen, die noch
nicht abschließend bestimmt sind. Sie markiert damit den Ausgangspunkt für weitere Arbeit.

## Der 9600-Baud-Panel-Bus

Zwischen Bedienpanel und PTC-Modul besteht ein separater Bus mit **9600 Baud**. Für einen
Auslese- oder Steuerzugriff eignet er sich nach den vorliegenden Messungen **nicht**:

- Der Steuerzustand (Betriebsart, Lüfterstufe) wird auf diesem Bus **kontinuierlich in
  den regulären Poll-Frames des Masters übertragen**; ein separierbares Einzelkommando
  konnte nicht identifiziert werden.
- Von einem Fremdgerät erzeugte Frames erreichen die Geräteklemme nachweislich
  byte-genau und korrekt kodiert (mit Logic-Analyzer verifiziert), werden vom Gerät
  jedoch nicht beantwortet. Identische Frames vom Original-Panel werden ab dem ersten
  Byte beantwortet.
- Dieses Verhalten war über mehrere Transceiver-Typen und Pegel reproduzierbar. Es
  deutet darauf hin, dass das Gerät die Signalquelle an einer analogen Eigenschaft der
  Wellenform unterscheidet, die mit Standardhardware nicht ohne Weiteres nachgebildet
  wird.

Der Auslese- und Steuerzugriff erfolgt daher über den internen **19200-Baud-Bus (HESP)**
am Steckverbinder X7. Ob und wie sich das Verhalten des 9600-Baud-Busses vollständig
erklären lässt, ist offen.

## Weitere Randbedingungen der Anlage

Diese Punkte betreffen jede Implementierung, die das Bedienpanel ersetzt oder ergänzt:

- **Zeitprogramme und Nachtabsenkung** werden im Bedienpanel geführt, nicht im
  LPC1758-Controller. Ohne Panel entfällt diese Funktion und muss anderweitig
  bereitgestellt werden.
- **Filter-Restlaufzeit:** Das Gerät führt eine Filterstandzeit (im Panel in Tagen
  angezeigt). Wird der Filter nach Ablauf nicht gewechselt, schaltet das Zentralgerät
  nach einer Frist selbsttätig ab. Der zugehörige Datenpunkt ist als `0x00ed`
  identifiziert (siehe [Datenpunkt-Referenz](dp-referenz.md)).

## Offene Punkte

| Thema | Stand |
|---|---|
| Zuordnung der 12 Flags in `0x0066` (Schaltausgänge) | offen — der Bypass-Status liegt separat in `0x0160` |
| Filter-Restlaufzeit `0x00ed` | über tägliches Dekrement bestätigt; der Dekrement-Zeitpunkt liegt nicht bei Mitternacht. Der Controller führt eine eigene Uhr (`0x032e`), die ohne Panel nicht gestellt wird; ob das Dekrement ihr folgt, ist offen |
| Benennung der einzelnen Betriebsstundenzähler in `0x02df` | erfordert Abgleich mit dem Panel-Systeminfo-Menü |
| Statuswort `0x01f6` (wechselt synchron zum Bypass) | Bedeutung offen |
| Rolle des STM32 (reine Frame-Brücke oder aggregierender Slave) | ohne Panel sendet er auf dem HESP-Bus nichts (siehe [Betrieb ohne Bedienpanel](anlage.md#betrieb-ohne-bedienpanel)); ob er mit Panel nur weiterreicht oder auch selbst Werte bildet, ist offen |
| Auslösung eines Geräte-Neustarts über X7 | kein entsprechender Frame gefunden |
| Benennung des Parameterblocks `0x0233`–`0x023e` | erfordert Abgleich mit dem geschützten Parametermenü |
| Vollständige Erklärung des 9600-Baud-Bus-Verhaltens | offen |
| Telegrammtyp 4 | beobachtet als Antwort auf ungültige Verzeichnis-Offsets, Nutzdaten `01 00`; vermutlich Fehlerantwort, weitere Codes unbekannt |
| Schaltschwelle des Sommer-Bypass | `0x015f` steht auf 12,0 (Zugriffsmaske `0xFF`). Über den Sommer aus Stundenwerten rekonstruiert (Rückwärmegrad offen ≈ 0,47, geschlossen 0,70–0,80): Der Bypass schloss, sobald die Frischluft unter etwa 11,6 °C lag; eine feste Mindesttemperatur der Zuluft erklärt die Daten schlechter (Zuluft fiel bei offenem Bypass bis 17,4 °C). Ein Nachweis durch Ändern des Werts steht aus. Martin Kneppe ordnet dem Wert nach der Modbus-Liste des Herstellers die Bezeichnung „Minimum Frischlufttemperatur (Bypass AUS)“ zu, was zur Rekonstruktion passt |
| Freigabe der PTC-Wärmeelemente ohne Panel | `0x0191` an Knoten 30 wird nur vom Panel geschrieben, in Eco-Sommer und Eco-Winter mit 0 (siehe [Datenpunkt-Referenz](dp-referenz.md#ptc-modul-knoten-30)); offen ist, was ohne Panel in Ofen und Komfort gilt |
| Abtau-Bit beim Anlauf der Wärmepumpe | an einer FWT 2-R steht Bit 7 von `0x006c` auch etwa 1,5 min beim Anlauf; an der P 2H-L noch nicht beobachtet |
| Bedeutung von `0x0104` (115 / 125) | an einer FWT 2-R als Abschaltgrenzen des Verdichters gedeutet; T13 (`0x0195`) erreicht an der P 2H-L im Dauerlauf bis 111 °C, eine Abschaltung dabei ist nicht beobachtet. Nach der Modbus-Liste des Herstellers kommt eher eine Grenze in Betracht, ab der die Kompressorleistung reduziert wird („Maximal Temperatur Kompressor (T13)“), keine Abschaltgrenze; gemessen ist das nicht |
| Weitere Bits in `0x0208` | Bit 25 (Anhebung), Bit 28 (Abtau-Magnetventil) und Bit 8 (Verdichter) sind in der [Datenpunkt-Referenz](dp-referenz.md) beschrieben. An der P 2H-L bisher stets gesetzt: Bits 1, 12, 31. Bits 9 und 15 fielen etwa vier Minuten vor dem Verdichter ab; am P2-Referenzgerät fehlt Bit 15 bei laufendem Verdichter, die beiden sind also nicht gleichbedeutend. An einer FWT 2-R folgt Bit 24 dem Bit 10 aus `0x01f8` und Bit 14 der Vorwärmung (an der P 2H-L noch nicht beobachtet). Bedeutung im Einzelnen offen |
| Lüfter während der Abtauung | `0x00f2` steht an P 2H-L und FWT 2-R gleichermaßen auf `[20, 60]`; an der FWT 2-R laufen die Lüfter beim Abtauen mit 20 % / 60 %, an der P 2H-L stehen sie still. Ursache offen |
| Bauart der Vorwärmung | die Wirkung ist an T8 nachgewiesen (bis etwa 20 K über T3). An drei Einschaltflanken zeigte der phasenweise gemessene Hausverbrauch (15-s-Werte) keinen Anstieg; jede Last über etwa 30 W wäre sichtbar gewesen. Ein elektrisches Heizregister ist damit unwahrscheinlich; die Modbus-Liste nennt eine Ansteuerung über ein Ventil. Woher die Wärme stammt, ist offen |
| Fühlerzuordnung `0x0194`/`0x022d` bei anderen Geräten | an einer FWT 2-R waren T1 und T10 gegenüber der hier bestimmten Zuordnung zunächst vertauscht benannt; der dortige Temperaturverlauf (`0x022d` bei laufender Wärmepumpe 3 bis 5 K wärmer als `0x0194`) spricht inzwischen ebenfalls für die hier bestimmte Zuordnung |

## Verwandte Quellen

- FHEM-Forum, Topic **96437** — erste öffentliche Beschreibung des HESP-Telegrammaufbaus
  derselben Herstellerfamilie.
- Für die neueren FWT-2.0-/T300-Geräte existieren **Modbus**-basierte Projekte; diese
  betreffen einen anderen Bus und sind auf den hier beschriebenen HESP-Binärbus nicht
  übertragbar.
- „Modbus Liste FWT2.0 ver2“ des Herstellers, geteilt in
  [ioBroker/AdapterRequests#223](https://github.com/ioBroker/AdapterRequests/issues/223). Sie
  beschreibt das Modbus-Modul, nicht HESP; die Modbus-Adressen sind nicht übertragbar,
  Parameterbezeichnungen lassen sich aber über Wert, Einheit und Wertebereich zuordnen
  (Hinweis Martin Kneppe).

## Beiträge

Messungen von weiteren Geräten der P-Serie sowie der verwandten Hermes-/WR3223-Baureihe
sind willkommen — insbesondere Datenpunkt-Zuordnungen anderer Ausbaustufen. Sie helfen,
gerätespezifische von baureihenweiten Eigenschaften zu trennen. Rückmeldungen und
Ergänzungen können über das
[Projekt-Repository](https://github.com/markusmauch/proxon-hesp) eingebracht werden.
