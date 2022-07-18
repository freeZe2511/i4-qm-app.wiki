# Stakeholder
* [Marcel Bartholet, M.Sc.](https://www.thm.de/mni/marcel-bartholet)
* [Prof. Dr. Christian Überall](https://www.thm.de/mni/christian-ueberall)
* [Smart Factory Mittelhessen](https://www.thm.de/mni/forschung/institute-gruppen/smart-factory-mittelhessen/sfm-ueberblick.html)

# Systemkontext
[[/images/diagrams/Systemkontext.png|Systemkontext]]

Abbildung 1 zeigt anschaulich auf, wie sich die App im Kontext der Smart Factory Mittel-
hessen an der THM bewegt. Dabei muss zwischen verschiedenen Systemen unterschieden
werden. Der Mitarbeiter wird mithilfe der digitalen Assistenz der App durch den Arbeits-
ablauf geführt. Die App kommuniziert mithilfe von MQTT mit dem Broker und sendet
bzw. empfängt Aufträge, Rezepturen oder Additive, welche für die Weiterbearbeitung
durch die App bereitstehen oder abgespeichert werden. Die gesendeten Daten können
wiederum für andere IoT-Geräte notwendig sein, um beispielsweise Maschinen zu starten,
Roboter zu beauftragen oder anderweitige Automatismen auszulösen. Rezepturen können
intern in der App erstellt und in Aufträge gewandelt werden, allerdings können Aufträge
auch von extern empfangen werden. Beispielsweise könnte im Webshop eine Bestellung
eines bestimmten Spritzgussteiles erfolgen, diese wird verarbeitet und als Auftrag über
den Broker per MQTT an die App gesendet. Genauso könnte bei einer Stornierung eine
Auftragslöschung per MQTT erfolgen

# Use Cases
[[/images/diagrams/UC1.png|Use Case 1]]

Das Use Case Diagramm, zu sehen in Abbildung 2, beschreibt die Verarbeitung eines
Auftrags. Beteiligt daran sind zwei Akteure. Der App User (Bearbeiter in der SFM) und
ein Kunde. Der Kunde gibt den Auftrag auf der Webseite auf. Der Auftrag geht nun in
der SFM ein. In der App wird die Liste der Aufträge aktualisiert und enthält nun den
neu eingegangenen Auftrag, der per MQTT übermittelt wurde.
Der Nutzer der App hat die Möglichkeit sich in die App einzuloggen, sich die Liste der
Aufträge anzuschauen und einen Auftrag zu mischen. Letzteres beinhaltet das Abwiegen
der Inhaltstoffe, das Eingeben der abgewogenen Mengen sowie das Starten der Maschine
mit der Mischung. Zudem kann der Nutzer nach dem Mischen der Mischung auch eine
Bewertung zum finalen Produkt abgeben.
***
[[/images/diagrams/UC2.png|Use Case 2]]

Das Use Case Diagramm, zu sehen in Abbildung 3, beschreibt das Erstellen eines Rezepts.
Der einzig beteiligte Akteur hierbei ist der App Nutzer. Dieser kann sich zunächst in
die App einloggen. Dann kann er die Rezepte Liste einsehen. Zudem kann er ein Rezept
erstellen. Dies beinhaltet Additive auszuwählen, die in die Rezeptur kommen sollen.
Außerdem muss die Menge der jeweiligen Additive eingegeben werden, die beteiligt sein
sollen. Hat der Nutzer ein Rezept angelegt, so kann er aus einem Rezept nun einen
Auftrag erstellen, der dann in die Übersicht der Aufträge befördert wird.
