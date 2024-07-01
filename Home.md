# Hinweise zu den Scripts  
  
## Fahrplan_to_NSPanel.ts  v1.3.0
  
Das Script liest die JSON-Daten von dem [Adapter Fahrplan](https://github.com/gaudes/ioBroker.fahrplan) aus dem Bereich Abfahrtstafeln. Es werden maximal die ersten 6 Abfahrten ausgelesen. Wenn der Verspätungsalarm im Script aktiv ist, wird auf dem NSPanel eine Popupnotifypage angezeigt mit Infomartionen. Das Script legt alle benötigten Objekte im Broker an.  
  
*  **Einstelllungen:**  
  
```typescript
/**
 * Allgemeine Einstellungen
 */
const dp_NSPanel: string = '0_userdata.0.NSPanel.1.'; // Standard 0_userdata.0.NSPanel.1.
const dp_Userdata: string = '0_userdata.0.NSPanel.allgemein.'; // Pafad unter 0_userdata.0  Automatisch wird "FahrplanAnzeiger.HaltestelleX.AbfahrtX" durch das Script erzeugt
const dp_Alias: string = 'alias.0.NSPanel.allgemein.'; // Pfad unter alias.0       Automatisch wird "FahrplanAnzeiger.HaltestelleX.AbfahrtX" durch das Script erzeugt

/**
 * Einstellungen für Halltestellen / Anzeigetafeln
 */
const nummernlHaltestellen: string[] = ['0', '2']; // Anzahl der Haltestellen / Anzeigetafeln
const anzahlAbfahrtenHaltestelle: number = 4; // Abfahrten an der Haltestelle -> mehr als 4 kann das NSPanel noch nicht anzeigen
const verspaetungPopupHaltestelle: boolean = true; // Bei Verspätung soll PopupNotifypage auf dem Panel angezeigt werden
const verspaetungszeitHaltestelle: number = 300; // Verspätungszeit in sek
let info: string = '';

/**
 * Einstellungen für Routen
 */
const NummernRouten: string[] = ['1']; // Anzahl der Routen
const anzahlAbfahrtenRoute: number = 4; // Abfahrten an der Route -> mehr als 4 kann das NSPanel noch nicht anzeigen
const verspaetungPopupRoute: boolean = true; // Bei Verspätung soll PopupNotifypage auf dem Panel angezeigt werden
const verspaetungszeitRoute: number = 300; // Verspätungszeit in sek

// Map für icon => [line.mode vom Fahrplan, Iconname aus der Icon-Datei (NSPanel)]
const fahrzeugMap = new Map([
    ['bus', 'bus'],
    ['train', 'train'],
]);

```  
**DP_NSPanel** ist die selbe Konstante, wie aus dem NSPanel-Script die Konstante "NSPanel_Path". Beide Werte müssen gleich sein.  
**DP_userdata** und **DP_Alias**: sind die Orte, wo das Script seine Objekt anlegt.  

**NummernHaltestellen**: Nummern der Abfahrtstafeln, die ausgewertet werden sollen. Zum Beispiel für `TimetableDepature1`wird `'1'`eingetragen. Die Nummern sind durch Komma zu trennen. Für jede Abfahrtstafel (Haltestelle) werden Objekte unter **FahrplanAnzeiger** angelegt.  
**AnzahlAbfahrtenHaltestelle**: Anzahl der Abfahrten die von jeder Haltestelle ausgelesen werden -> Das Panel kann nur 4 Abfahrten anzeigen.  
**VerspaetungPopupHaltestelle** und **VerspaetungszeitHalstestelle**: damit wird festgelegt, ob eine Meldung angezeigt werden soll und wie groß die Verspätung (in sek) sein muss.  
  

 Für die Routen werden die Einstellungen seperat durch geführt.

 Wenn keine Auwertung erfolgen soll, dann muss das Array von NummernHaltestellen bzw. NummernRouten leer bleiben `[]`     

**FahrzeugMap** ist ein Mapping, wo dem Fahrzeugnamen (line.mode) aus dem Fahrplan ein Iconname aus der Icondatei (NSPanel) zugewiesen werden kann. Sollte vom Fahrplan ein Fahrzeugname gesendet werden, der in der Map nicht vorhanden ist, wird eine Fehlermeldung ins Log geschrieben und als  Standard-Icon das Info Symbol (information-outline) gesetzt.

* **Pageconfig im Panel-Script**  
  
```typescript
let FahrplanEntities:PageType =
{
    'type': 'cardEntities',
    'heading': 'Zepernick',
    'useColor': true,
    'items': [
        { id: AliasPath + 'FahrplanAnzeiger.Haltestelle0.Abfahrt0'},
        { id: AliasPath + 'FahrplanAnzeiger.Haltestelle0.Abfahrt1'},
        { id: AliasPath + 'FahrplanAnzeiger.Haltestelle0.Abfahrt2'},
        { id: AliasPath + 'FahrplanAnzeiger.Haltestelle0.Abfahrt3'}
    ]
};
```
  
* **Hinweise**  
Beim ersten Start kann es zu Meldungen im ioBroker kommen, da die Datenpunkte erst angelegt werden müssen. Aktuell wird eine Page **CardEntities** empfohlen. Für die PopupNotifypage ist das Layout 1 ausgewählt, um alle Informationen anzeigen zu können.  
  
![Bild 2](https://user-images.githubusercontent.com/101348966/230870729-a3354f27-c44c-44bb-8c79-b48d044c57aa.jpeg)
![Bild 3](https://user-images.githubusercontent.com/101348966/230870781-686327b0-669b-46e6-9125-4e090106a48d.jpeg)
  

***

## Abfall_to_NSPanel.ts V5.1.2

* **Einstellungen:**  

```typescript
const idTrashData: string = 'ical.0.data.table'; // Datenpunkt mit Daten im JSON Format
const idUserdataAbfallVerzeichnis: string = '0_userdata.0.Abfallkalender'; // Name des Datenpunktverzeichnis unter 0_userdata.0 -> Strandard = 0_userdata.0.Abfallkalender
const idAliasPanelVerzeichnis: string = 'alias.0.NSPanel.allgemein'; //Name PanelVerzeichnis unter alias.0. Standard = alias.0.NSPanel.1
const idAliasAbfallVerzeichnis: string = 'Abfall'; //Name Verzeichnis unterhalb der idPanelverzeichnis  Standard = Abfall

const delCharLeft: number = 0; // x Zeichen links vom Event abziehen, wenn vor dem Eventname noch Text steht z.B. Strassenname; Standard = 0
const delCharRight: number = 0; // x Zeichen rechts vom Event abziehen, wenn nach dem Eventname noch Text steht z.B. ein Datum; Standard = 0

const jsonEventName1: string = 'Gelbe Tonne, Biotonne, Restmülltonne'; // Vergleichstring für Schwarze Tonne
const customEventName1: string = 'Ohne Papiertonne';        // benutzerdefinierter Text für schwarze Tonne
const jsonEventName2: string = 'Gelbe Sack'; // Vergleichstring für Gelbe Tonne / Sack
const customEventName2: string = '';        // benutzerdefinierter Text für gelbe Tonne
const jsonEventName3: string = 'Gelbe Tonne, Biotonne, Restmülltonne, Blaue Papiertonne, Restmülltonne 4-wöchentlich';    // Vergleichstring für Blaue Tonne
const customEventName3: string = 'Mit Papiertonne';       // benutzerdefinierter Text für blaue Tonne
const jsonEventName4: string = 'Biomüll';   // Vergleichstring für Braune Tonne
const customEventName4: string = '';        // benutzerdefinierter Text für braune Tonne

```  
**delchartLeft / delChartRight** damit können die Zeichen vor `left` und hinten `right` vom Eventnamen aus dem iCal-Adapter gelöschht werden. z.B. steht im JSON vom ICal als event -> `Straße - Papier - 06.09.22`  
```json
{"date":"Übermorgen ","event":"Straße - Papier - 06.09.22","_class":"ical_Abfall ical_dayafter","_date":"2022-09-05T23:00:00.000Z","_end":"2022-09-06T23:00:00.000Z", ...
```
und ihr wollt / müsst Anfang und Ende löschen, damit nur noch `Papier` übrig bleibt, weil sich ggf. das Datum hinten immer ändert oder der Strassenname euch stört. Dann muss die Einstellung der Parameter so sein.  
```typescript
const delCharLeft: number = 9;
const delCharRight: number = 11;
```
Ihr müsst immer mit 1 anfangen zu zählen. Von vorne, wie von hinten.  
  
**jsonEventNameX** ist der Name aus den iCal - Daten, der zum Verglich genutzt wird. Achtet darauf, dass wenn ihr den Eventnamen mit den Parametern oben beschneidet, hier auch den gekürte name eingetragen wird. Im DebugLog könnt ihr sehen, wie der Eventname aussieht
```
script.js.common.Testcenter.Abfall_to_NSPanelbeta: Datum: Übermorgen
script.js.common.Testcenter.Abfall_to_NSPanelbeta: Event: Papier
script.js.common.Testcenter.Abfall_to_NSPanelbeta: Kontrolle Leerzeichen %Papier%
script.js.common.Testcenter.Abfall_to_NSPanelbeta: Abfallnummer: 1
```
  
**customEventNameX** hier kann ein eigner Eventname gesetzt werden, der auf dem Panel angezeigt werden soll. Wenn die Konstante leer bleibt, wird der Name vom der Konstante `jsonEventNameX` genutzt.

* **Pageconfig im Panel-Script**  
  
```typescript
let Abfall: PageType =
        {
            'type': 'cardEntities',
            'heading': 'Abfallkalender',
            'useColor': true,
            'subPage': false,
            'items': [
                { id: 'alias.0.NSPanel.Abfall.event1',icon: 'trash-can'},
                { id: 'alias.0.NSPanel.Abfall.event2',icon: 'trash-can'},
                { id: 'alias.0.NSPanel.Abfall.event3',icon: 'trash-can'},
                { id: 'alias.0.NSPanel.Abfall.event4',icon: 'trash-can'}
            ]
        };
```
  
* **Hinweise**  
Wenn im Script die Konstante "Debug" auf True steht, bekommt man im Log das Event vom Kalender angezeigt und kann es besser verglichen mit den Konstanten der Tonnen. Die meisten Fehler entstehen durch Leerzeichen.