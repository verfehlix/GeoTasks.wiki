# UI Sketches

### Task List Activity 

Die Task List Activity hat oben die normale Status Bar mit dem App Titel + Hamburger Menu links, das beim klicken (oder vom Rand reinwischen) ausfährt. 

Man hat eine normale Liste mit den Tasks, beim Drücken dieser kommt man in die Detail-Ansicht eines Tasks. 

Der runde Button unten erstellt einen neuen Task (siehe **Add New Task**). 

Optional (wenns nicht zu viel Arbeit ist können wir auch noch eine Such / Filter Maske für die Task Liste (befindet sich zwischen Status Bar und eigentlicher Task List im Sketch) einbauen, aber das wär schon ziemlich advanced :smiley:.  

Hier ein kurzer Sketch wie ich mir das vorgestellt hab:
![activity_task_list](https://cloud.githubusercontent.com/assets/7032914/14410747/85c5fdbc-ff36-11e5-9f85-81ef47b7886a.jpg)

### Add New Task Activity 

Die Add New Task Activity ist der offiziellen Google Calendar "Neuer Termin" Activity nachempfunden, da ich die eigentlich ziemlich nice und einfach zu bedienen finde. 

Die Status Bar ist sozusagen zwei zeilig, man hat ganz oben einen _Back _und einen _Speichern _Button, darunter eine Eingabe Box für den Titel des Tasks. 

Darunter befinden sich dann verschiedene Unterteilungen (jeweils durch Icons gekennzeichnet) in denen man die detaillierten Infos eintragen kann (Beschreibung, Ort, Radius, Fölligkeitsdatum).
 
* **Beschreibung**: Wird direkt eingetippt (per Tastatur)
*  **Ort**: Beim klick auf "Ort hinzufügen" öffnet sich eine Suchmaske für Google Orte, müsste eigentlich per Api verfügbar sein. Zusätzlich zu den Ergebnissen der Suche sollte man hier die Möglichkeit haben, den aktuellen Standort als Ort hinzuzufügen.
* **Radius**: Kann per Schieberegler oder eintippen eingegeben werden.
* **Fälligkeitsdatum:** Erst muss der Schalter "angemacht" werden, dann kann erscheint darunter eine Auswahl für Datum und Uhrzeit (beides von Android direkt verfügbar soweit ich weiß).

Hier der dazugehörige Sketch:
![activity_add_new_task](https://cloud.githubusercontent.com/assets/7032914/14410748/85d61508-ff36-11e5-8ee2-d5b61edb2904.jpg)

Und hier noch ein Screenshot von der offiziellen Google Calendar "Neuer Termin" Activity:

![screenshot_20160410-161706](https://cloud.githubusercontent.com/assets/7032914/14410844/1a567f0e-ff39-11e5-88c4-665282895918.png)