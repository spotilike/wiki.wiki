# Ort

Orte sind eines der grundlegenden Konzepte in spotilike. Während die Spots einen sehr spezifischen Ort darstellen, der mit den Längengradwerten lokalisiert werden kann, und Städte eine eher generische Region darstellen, die ein weites Gebiet auf tDie Karte, ein Ort ist etwas zwischen einem Ort und einer Stadt. Ein fleckiger Ort repräsentiert einen bestimmten Bereich, der sich normalerweise innerhalb einer Stadt befindet. Ein Ort hat zwar eine Adresse ähnlich einem Spot, aber er hat auch einen Radius in Metern, der die Umgebung abdeckt.

<p align="center">
Orte (Listenbildschirm)
<br>
<img width="2000" 
src="
https://github.com/spotilike/wiki/assets/76701186/aa627144-6eb0-4d8e-844b-b1bb0be896bc
">
<br>
<a href="
https://manager.spotilike.com/web/places
">
https://manager.spotilike.com/web/places
</a>
</p>

Orte wurden hauptsächlich für die Geofencing-Funktion der spotilike Anwendungen zusammen mit Spots verwendet. Die Geofencing-Funktion ermöglicht es uns, Deals in Form von Benachrichtigungen an die Endbenutzer zu senden, wenn sie den Geofence eines Ortes oder eines Spots betreten. Die Spot Geofence-Pushes sind ausschließlich lokal, und es gibt keine Backend-Anfragen, aber im Falle von Orten, wenn ein Benutzer einen Geofence eines Ortes betritt, senden wir eine Liste aller Deals und der Kategorien dieser gepushten Deals an das Backend und als Ergebnis sendet uns das Backend einen Deal, der für den Benutzer relevant ist, den er zuvor nicht gesehen hat.

Auf dem Bildschirm Orte wird die Liste aller Orte im Managerportal angezeigt, wie oben gezeigt. In der Spalte Kategorie wird die Kategorie angezeigt, zu der dieser Ort gehört. Es gibt drei Kategorien, nämlich A, B und C. Jede dieser Kategoriestufen wurde für unterschiedliche Preise für die Orte erstellt. Die Ortstarife wurden im Managerportal nicht zum Generieren von Rechnungen verwendet. Die Preisgestaltungsfunktion in Bezug auf Orte wird derzeit überarbeitet. Wir werden es im nächsten Abschnitt betrachten.

# Ein Ort im Detail:

Der Ortsbildschirm besteht aus fünf Abschnitten, die wir nacheinander beschreiben werden. Diese Abschnitte umfassen die obere Leiste, Informationen, Kartenansicht, verbundene Kategorien und verbundene Angebote.

In der oberen Leiste befinden sich vier Schaltflächen. Der erste Button ist Preis Konfigurationen. Zum Zeitpunkt der Erstellung dieses Dokuments befindet sich diese Funktion in der Entwicklung. Die Idee ist monatliche und jährliche Preise für alle spotilike Kategorien für jeden Ort zu kreieren. Je nach Standort und Bedeutung eines Ortes kann die Preisgestaltung variieren. Darüber hinaus besteht die Idee darin, den Kunden auch die Möglichkeit zu bieten, entweder Exklusivrechte für alle Kategorien für einen Ort zu geben, d.h. einen Ort mit exklusiven Rechten zu mieten. Oder sie können einige der Kategorien buchen.

Lassen Sie uns dieses Konzept anhand eines Beispiels verstehen. Nehmen wir an, es handelt sich um den Bertha-von-Suttner-Platz. Nehmen wir nun an, ein Kunde (z.B. Blues Burger) im Bertha-von-Suttner-Platz-Bereich möchte, dass, wenn Benutzer diesen Ort betreten, wenn die spotilike App einen Deal der Kategorie Restaurant anzeigen möchte, es immer ein Deal für Blues Burger sein sollte. Um dies zu erreichen, kann Blues Burger die Restaurantkategorie des Ortes Bertha-von-Suttner-Platz mieten. Betrachten wir nun ein zweites Szenario, in dem der Ort der Friedensplatz in Bonn ist. Nun möchte der Kunde MediaMarkt, dass, wann immer die spotilike Nutzer diesen Ort betreten, egal welche Kategorie von Deal ihnen gepusht wird, es immer der Deal sein soll, der meinem MediaMarkt angeboten wird. Um das zu erreichen, können sie exklusive Rechte am Friedensplatz erwerben. Wenn also ein Deal an die Nutzer gepusht wird, die den Geofence des Ortes Friedensplatz betreten, kann einer der Deals von MediaMarkt angezeigt werden.

<p align="center">
Platz (Bildschirm anzeigen)
<br>
<img width="2000" 
src="
https://github.com/spotilike/wiki/assets/76701186/0a7e9de8-4406-4a64-bbbd-6e1e8390d9cb
">
<br>
<a href="
https://manager.spotilike.com/web/places/J2w4YEmkb9DMryk1UMAO7Rp3n1qPzlQN
">
https://manager.spotilike.com/web/places/J2w4YEmkb9DMryk1UMAO7Rp3n1qPzlQN
</a>
</p>

Die zweite Schaltfläche in der oberen Leiste ist Verbindungen. Wie der Name schon sagt, dient diese Ansicht dazu, Kategorien und Angebote mit einem Ort zu verbinden. Nur die Deals, die zu den ausgewählten Kategorien gehören, werden an die Endbenutzer übertragen, wenn sie diesen Ort betreten.

<p align="center">
Place > Verbindungen
<br>
<img width="2000" 
src="
https://github.com/spotilike/wiki/assets/76701186/ff52cf6a-8a76-4dd7-96c1-2a1cf0af00da
">
<br>
<a href="
https://manager.spotilike.com/web/place/JkmvRZpE81GaOyoeUqAgKWbqoDP3XQ0n/connections
">
https://manager.spotilike.com/web/place/JkmvRZpE81GaOyoeUqAgKWbqoDP3XQ0n/connections
</a>
</p>

Die letzten beiden Schaltflächen in der oberen Leiste sind Editieren (Bearbeiten) und Loeschen (Löschen), die genau das tun, was ihre Namen vermuten lassen.

Der nächste Abschnitt in der Ansicht Ort (Anzeigen) enthält Informationen. Es zeigt den Titel, die Region (auch bekannt als spotilike city), die Adresse und ähnliche Informationen. Es zeigt auch, ob ein Ort aktiv ist oder nicht und auch die Preiskategorie. Wie bereits erwähnt, sind die Preiskategorien veraltet und durch Platzpreiskonfigurationen zu ersetzen.

Der Kartenausschnitt eines Ortes zeigt in der Kartenansicht die Region, in der sich der Ort befindet. Die letzten beiden Abschnitte zeigen die Listen der verbundenen Kategorien.ies und verbundene Angebote zu diesem Ort.

# Wie erstelle/bearbeite ich einen Ort?

<p align="center">
<img width="2000" 
src="
https://github.com/spotilike/wiki/assets/76701186/37ca3da0-223f-422c-877e-7679abd6f1ea
">
</p>

Ein Ort für sich allein hat nicht viele Details. Sobald jedoch ein Ort erstellt wurde, können weitere Informationen in Form von verbundenen Kategorien, verbundenen Angeboten und Preiskonfigurationen für Ortskategorien beigefügt werden. Ein Ort hat ein eine Preiskonfiguration, die Preiskonfigurationen für mehrere Ortskategorien enthält. Jeder Ort Die Kategoriepreiskonfiguration enthält die monatlichen und jährlichen Preise sowie boolesche Werte (monatlich, jährlich), um sicherzustellen, welcher Preis für diese Kategorie angewendet werden soll.

<p align="center">
Allgemein - Ort anlegen / bearbeiten (Formularbildschirm)
<br>
<img width="2000" 
src="
https://github.com/spotilike/wiki/assets/76701186/00d9f78d-4437-4eee-99a6-504595caf554
">
<br>
<a href="
https://manager.spotilike.com/web/places/new
">
https://manager.spotilike.com/web/places/new
</a>
</p>

Im allgemeinen Teil des Formulars Ort anlegen / bearbeiten werden wir gebeten, einen Namen, eine Region, eine Preiskategorie (Preiskategorie) und einen Aktiv anzugeben. Ein Ort kann nur gespeichert werden, wenn er einen gültigen Namen und eine Region hat. Alle anderen Felder sind an der Zeitpunkt der Erstellung eines neuen Ortes und kann später eingegeben werden. Dies gilt nicht nur für diesen Teil des Formulars, sondern auch für den nächsten Teil.

Im Adressteil des Formulars gibt es eine Reihe von Feldern, die alle mit der Platzierung des Ortes auf der Weltkarte zusammenhängen.

<p align="center">
Adresse - Ort anlegen / bearbeiten (Formularbildschirm)
<br>
<img width="2000" 
src="
https://github.com/spotilike/wiki/assets/76701186/9d82aade-a385-428f-8c99-8065f1fdfb11
">
<br>
<a href="
https://manager.spotilike.com/web/places/new
">
https://manager.spotilike.com/web/places/new
</a>
</p>