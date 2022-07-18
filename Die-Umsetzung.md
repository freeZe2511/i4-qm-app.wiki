# UML-Datenmodell
[[/images/diagrams/UML-Diagramm.png|UML-Datenmodell]]

# MQTT
[[/images/diagrams/mqtt_renew.png|MQTT-Modell]]

# Funktionen
<table>
  <tr>
    <td valign="top"><img src="images/app/Login1.png"></td>
    <td valign="top"><img src="images/app/Login2.png"></td>
    <td valign="top"><img src="images/app/Home.png"></td>
  </tr>
</table>
In Abbildung 27 ist die Login-Seite zu sehen, an die man als erstes verwiesen wird. Dort
kann sich der Benutzer mit seiner vierstelligen Benutzer-ID einloggen (Abb. 28) und wird
an die Homepage weitergeleitet. Beim Login wird sichergestellt, dass die Eingabe nur
aus vier Nummern bestehen kann. Auf dem Gerät wird eine Nutzer-Session angelegt,
sodass der Nutzer in der App angemeldet bleibt, bis er sich wieder ausloggt. Auf der
Homepage (Abb. 29) erhält der Nutzer grundlegende Informationen zum aktuellen Stand.
Dort wird die Anzahl der Aufträge jeweils in ihren drei Kategorien (offen, gemischt,
bewertet) gelistet, sowie die Daten des nächsten anstehenden Auftrages, des neuesten
Auftrages und des ältesten Auftrages angezeigt. Außerdem wird die aktuelle Anzahl der
angelegten Rezepturen sowie die verfügbaren Additiven angezeigt

<table>
  <tr>
    <td valign="top"><img src="images/app/Menu.png"></td>
    <td valign="top"><img src="images/app/Settings.png"></td>
    <td valign="top"><img src="images/app/AdditiveList.png"></td>
  </tr>
</table>

Das Menü in Abb. 30 ist ein Flyout-Menü auf der linken Seite der App. Dieses enthält alle
Menü-Items zur Navigation. Das mittlere Bild (Abb. 31) zeigt die Settings-Seite, in der
verschiedene Einstellungen vorgenommen werden können. Zum aktuellen Zeitpunkt sind
diese allerdings aus zeitlichen Gründen nur Platzhalter ohne Funktionalität, welche aber
in zukünftigen Entwicklungs-Iterationen implementiert werden können. Außerdem wird in
Abb. 32 die Seite angezeigt, welche vom Menü aus unter Additive erreichbar ist. Dort ist
eine Auflistung aller aktuell verfügbaren Additive zu sehen. Eine Anzahl wird angegeben
und, falls durch die empfangene MQTT-Nachricht der Additive vorhanden, ein Bild
angezeigt, sowie ID, Name und empfohlene Dosierung. Außerdem lässt sich die angezeigte
Liste nach ID oder Name auf- oder absteigend sortieren. Diese Liste soll die verfügbaren Additive beispielsweise im Lager wiederspiegeln, und wird daher bei Bedarf regelmäßig
geupdatet. Dies soll eine Vorstufe zu einer möglichen späteren Implementierung eines
smarten Lagers sein, dass verfügbare Additive speichert, aus den erfüllten und gemischten
Aufträgen die aktuellen Kapazitäten berechnen kann und dadurch zur Neige gehende
Additive automatisch nachbestellt.

<table>
  <tr>
    <td valign="top"><img src="images/app/RecipeList1.png"></td>
    <td valign="top"><img src="images/app/NewRecipe1.png"></td>
    <td valign="top"><img src="images/app/NewRecipe2.png"></td>
  </tr>
</table>
In Abbildung 33 ist die Liste der Rezepturen zu sehen, welche aus dem Menü unter Recipes
navigiert werden kann. Diese zeigt alle gespeicherten Rezepturen an, mit ID, Namen, Be-
schreibung, und der Häufigkeit ihrer Benutzung. In der Toolbar ist ein Hinzufügen-Button,
welcher zur Seite aus Abb. 34 führt. Außerdem ein Löschen-Button, der alle Rezepturen
löscht. Diese werden allerdings per MQTT an das entsprechende Backup-Topic gesendet.
Zuletzt lässt sich auch diese Liste sortieren. Beim Hinzufügen erscheint eine Seite, auf
der man den Namen und eine Beschreibung der Rezeptur eintragen kann sowie die
verfügbaren, gewünschten Additive mit gewünschter Dosierung auswählt. In Abb. 35 sieht
man dann beispielhaft, wie das Anlegen aussehen kann. Der Speicher-Button ist nun
auch aktiviert, da er durch bestimmte Kriterien wie leere Felder oder keine ausgewählten
Additive deaktiviert wird. Zusätzlich könnte man mit dem Reset-Button in der Toolbar
das ganze Rezeptur-Formular leeren. Bei Fertigstellung wird das neue Rezept per MQTT
an das entsprechende Topic geschickt.

<table>
  <tr>
    <td valign="top"><img src="images/app/RecipeDetail.png"></td>
    <td valign="top"><img src="images/app/Transform1.png"></td>
    <td valign="top"><img src="images/app/Transform2.png"></td>
  </tr>
</table>
Beim Auswählen einer Rezeptur aus der Liste wird man auf die Detail-Seite dieser
Rezeptur geführt (Abbildung 36). Dort sind neben der ID, Name und Beschreibung
auch die Inhaltsliste mit Additiven sowie die Häufigkeit der Benutzung zu sehen. Sind
Rezepte einmal angelegt kann man aus ihnen beliebig oft einen Auftrag generieren, dies
ist die Zahl der Häufigkeit der Benutzung. In der Toolbar sind verschiedene Funktionen
durch Buttons dargestellt, das Editieren einer Rezeptur, das Kopieren derer, um eine
Rezeptur ähnlich aber verändert zu speichern, und das Löschen. Allerdings ist bisher
nur das Löschen implementiert, die anderen beiden sind Platzhalter für eine spätere
Implementierung. Auf der Transform-Seite (Abb. 37) lässt sich nun eine Rezeptur in
einen konkreten Auftrag überführen. Dazu sind zunächst nochmal alle Additive sowie
Name und Beschreibung aufgelistet. In den Eingabefeldern müssen noch die verschiedenen
Parameter eingegeben werden, welche einen richtigen Auftrag ausmachen. Dabei muss das
Sollgewicht eines einzelnen Spritzguss-Teiles, die benötigte Anzahl an Teilen sowie das
Datum und Uhrzeit zur Fertigstellung eingegeben werden. Bei korrekter Eingabe wird der
Auftrags-Button aktiviert und der Auftrag wird erstellt (Abb. 38). Soll ein Additiv zwar
im Rezept verwendet werden, doch aktuell nicht verfügbar sein, so kann das Rezept nicht
in einen Auftrag überführt werden, bis das Additiv durch eine MQTT-Nachricht wieder
empfangen wird und somit weiterführend im Lager wieder verfügbar ist. Dadurch soll sicher gestellt werden, dass keine Aufträge erstellt werden, die gar nicht erst ausführbar sind.

<table>
  <tr>
    <td valign="top"><img src="images/app/OrdersList.png"></td>
    <td valign="top"><img src="images/app/OrderDetail1.png"></td>
    <td valign="top"><img src="images/app/OrderDetail2.png"></td>
  </tr>
</table>
In Abb. 39 ist die Liste der Aufträge zu sehen, welche auch aus dem Menü angesteuert
wird. Angezeigt wird pro Eintrag die ID, die Stückzahl, wann der Auftrag eingegangen ist
und bis wann der Auftrag fertig sein muss. Letzteres ist farblich verschieden hervorgeho-
ben, je nachdem wie wenig Zeit noch bleibt. Auch diese Liste kann anhand verschiedener
Kriterien auf- oder absteigend sortiert werden. Wählt man nun einen dieser Aufträge
aus, um den Auftrag zu bearbeiten und die Mischung anzulegen, kommt man nach einer
Bestätigung auf die Detailseite des Auftrags (Abb. 40). Dort sind abermals die wichtigen
Information ausgeführt. Darüber hinaus das nun wichtigste Element der Seite: die Liste
mit den Additiven. Um eine digitale Assistenz zu gewährleisten, müssen die Additive
schrittweise abgearbeitet werden. Zunächst wurde das abzuwiegende Gewicht pro Additiv
aus dem Gesamtgewicht und der Stückzahl sowie der Dosierung berechnet. Dieses gilt es
nun möglichst genau abzuwiegen und das Ergebnis in das Zahlenfeld einzutragen. Bei
Bestätigung der Eingabe wird die aktuelle Dosierung auf Grundlage des abgewogenen
Gewichts berechnet, wodurch der Nutzer die Abweichung zur Zieldosierung erkennen
kann. Mit dem Abhaken der Checkbox ist der Arbeitsschritt pro Additiv abgeschlossen.
Erst wenn alle Additive abgearbeitet wurden, wird der Button zur Fertigstellung aktiviert
(siehe Abb. 41). Der Auftrag wird nun per MQTT verschickt, dass dieser nun fertig
zur Weiterverarbeitung bezüglich des Spritzgusses ist und erscheint in der App auf der
Verlaufs-Seite (History). Auch hier wird sicher gestellt, dass der Auftrag nicht angesetzt
werden kann, wenn Additive nicht verfügbar sind. In diesem Fall würde die Liste sowie
der Fertig-Button deaktiviert werden. In der Toolbar ist ein Platzhalter vorgesehen, um
später einen Auftrag, der beispielsweise extern rein kam, als eine Rezeptur zu speichern.

<table>
  <tr>
    <td valign="top"><img src="images/app/History1.png"></td>
    <td valign="top"><img src="images/app/HistoryDetail1.png"></td>
    <td valign="top"><img src="images/app/Feedback1.png"></td>
  </tr>
</table>
Der nun bearbeitete Auftrag wird in der Verlaufsliste aufgeführt (Abb. 42). Dort erkennt
man die Schlüsselinformationen ID, das Datum der Fertigstellung und den Status. Dieser
ist hier entweder Mixed oder Rated. Ein gemischter Auftrag ist bereit für den Spritzguss
in der Maschine, durch Auswählen kommt der Nutzer auf die Detailansicht (Abb. 43).
Dort sind alle Informationen zum Auftrag hinterlegt. Hier kann der Auftrag nach dem
Spritzgussvorgang zum Qualitätsmanagement bewertet werden mithilfe des Feedback-
Buttons. Der Nutzer wird nun zur Feedback-Seite weitergeleitet (Abb. 44). Hier können
nun verschiedene Kriterien zwischen 1 bis 9 bewertet werden, sowie ein kurzes Feedback
in Textform geschrieben werden. Nachdem dieses Formular vollständig ausgefüllt wurde
(siehe Abb. 45), lässt es sich abschicken. Auch hier wird der Auftrag mit seinem Feedback
ans entsprechende MQTT-Topic gesendet.

<table>
  <tr>
    <td valign="top"><img src="images/app/Feedback2.png"></td>
    <td valign="top"><img src="images/app/History2.png"></td>
    <td valign="top"><img src="images/app/HistoryDetail2.png"></td>
  </tr>
</table>
Wie man in Abbildung 46 erkennen kann, erscheint der Auftrag nun als Rated in grün.
Wählt man diesen aus, kommt man wieder zur Detailansicht (Abb. 47), allerdings steht
hier nun neben allen Informationen auch noch die Bewertung anstelle des Feedback-
Buttons, ein Auftrag kann also nur einmal endgültig bewertet werden. Generell lassen
sich die Verläufe löschen mithilfe des Lösch-Buttons in der Toolbar und werden dabei
ebenfalls an das entsprechende Backup-Topic gesendet.