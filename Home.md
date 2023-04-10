# Hinweise zu den Scripts  
  
## Fahrplan_to_NSPanel.ts  
  
Das Script liest die JSON-Daten von dem [Adapter Fahrplan](https://github.com/gaudes/ioBroker.fahrplan) aus dem Bereich Abfahrtstafeln. Es werden maximal die ersten 6 Abfahrten ausgelesen. Wenn der Verspätungsalarm im Script aktiv ist, wird auf dem NSPanel eine Popupnotifypage angezeigt mit Infomartionen. Das Script legt alle benötigten Objekte im Broker an.  
  
*  **Einstelllungen:**  
  
```
const DP_NSPanel: string = '0_userdata.0.NSPanel.Flur.';        // Standard 0_userdata.0.NSPanel.1.
const DP_userdata: string = '0_userdata.0.NSPanel.Allgemein.';        // Pafad unter 0_userdata.0  Automatisch wird "FahrplanAnzeiger.HaltestelleX.AbfahrtX" durch das Script erzeugt
const DP_Alias: string = 'alias.0.NSPanel.allgemein.';         // Pfad unter alias.0       Automatisch wird "FahrplanAnzeiger.HaltestelleX.AbfahrtX" durch das Script erzeugt
const AnzahlHaltestellen: number = 1;               // Anzahl der Haltestellen / Anzeigetafeln
const VerspaetungPopup: boolean = true;             // Bei Verspätung soll PopupNotifypage auf dem Panel angezeigt werden
const Verspaetungszeit:number = 300;                // Verspätungszeit in sekunden
```  
**DP_NSPanel** ist die selbe Konstante, wie aus dem NSPanel-Script die Konstante "NSPanel_Path". Beide Werte müssen gleich sein.  
**DP_userdata** und **DP_Alias**: sind die Orte, wo das Script seine Objekt anlegt.  
**AnzahlHaltestellen**: Anzahl der Abfahrtstafeln, die ausgelesen werden sollen. Diese müssen im Adapter an erster Stelle und fortlaufen sein. Für jede Abfahrtstafel (Haltestelle) werden Objekte unter **FahrplanAnzeiger** angelegt.  
**VerspaetungPopup** und **Verspaetungszeit**: damit wird festgelegt, ob eine Meldung angezeigt werden soll und wie groß die Verspätung (in sek) sein muss.  

* **Pageconfig im Panel-Script**  
  
```
let FahrplanEntities = <PageEntities>
{
    'type': 'cardEntities',
    'heading': 'Zepernick',
    'useColor': true,
    'items': [
        <PageItem>{ id: AliasPath + 'FahrplanAnzeiger.Haltestelle0.Abfahrt0'},
        <PageItem>{ id: AliasPath + 'FahrplanAnzeiger.Haltestelle0.Abfahrt1'},
        <PageItem>{ id: AliasPath + 'FahrplanAnzeiger.Haltestelle0.Abfahrt2'},
        <PageItem>{ id: AliasPath + 'FahrplanAnzeiger.Haltestelle0.Abfahrt3'},
        <PageItem>{ id: AliasPath + 'FahrplanAnzeiger.Haltestelle0.Abfahrt4'},
        <PageItem>{ id: AliasPath + 'FahrplanAnzeiger.Haltestelle0.Abfahrt5'}
    ]
};
```
  
* **Hinweise**  
Beim ersten Start kann es zu Meldungen im ioBroker kommen, da die Datenpunkte erst angelegt werden müssen. Aktuell wird eine Page **CardEntities** empfohlen. Für die PopupNotifypage ist das Layout 1 ausgewählt, um alle Informationen anzeigen zu können.  
  
![Bild 2](https://user-images.githubusercontent.com/101348966/230870729-a3354f27-c44c-44bb-8c79-b48d044c57aa.jpeg)
![Bild 3](https://user-images.githubusercontent.com/101348966/230870781-686327b0-669b-46e6-9125-4e090106a48d.jpeg)

