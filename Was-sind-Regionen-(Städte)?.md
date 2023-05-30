# Regionen (Städte)

Der Hauptzweck des spotilike managerportals Städte besteht darin, verschiedene Spots und Orte einfach zu unterteilen. Diese Unterscheidung funktioniert, aber um Grenzfälle einzubeziehen, die auftreten können, haben wir beschlossen, die "Städte" in "Regionen" umzubenennen und ein neues Feld mit dem Namen der Stadt einzuführen, die von der Region entkoppelt ist.

Die Screenshots der Städte, die hier gezeigt werden, zeigen, wie die Regionsauswahl den Nutzern der spotilike App angezeigt wird und wie die Administratoren sie im Listenbildschirm des Managerportals sehen.

<p align="center">
<img width="500" 
src="
https://github.com/spotilike/wiki/assets/76701186/4c7d303a-32c8-43df-88dc-181f28cb213f
">
<br>
App > Regionsauswahl
</p>

Die Managerportal-Administratoren können die Inhalte, die den Endbenutzern angezeigt werden, einfach verwalten, indem sie den Inhalt von Regionen und den zugehörigen Entitäten ändern. Sie können eine Region auch vollständig deaktivieren.

<p align="center">
Regionen (Listenbildschirm)
<br>
<img width="2000" 
src="
https://github.com/spotilike/wiki/assets/76701186/df492b56-62d2-4b21-9288-1551d122f78c
">
<br>
<a href="
https://manager.spotilike.com/web/cities
">
https://manager.spotilike.com/web/cities
</a>
</p>

In der spotilike Mobile App können die Nutzer durch die Städteauswahl schnell zwischen den Regionen wechseln. Wenn Sie zu einer anderen Region wechseln, sehen sie die Spots, Orte und Angebote der neu ausgewählten Region.

# Eine Region im Detail:

Die spotilike Stadt fungiert als Container für die Spots und Orte. Im Informationsbereich können wir sehen, dass es außer dem Titel die Start- und Endpostleitzahlen hat. Positionsinformationen wie Breitengrad, Längengradwerte und der ungefähre Radius. Es hat auch einen aktiven Schalter, der verwendet werden kann, um eine Stadt für die Benutzer der mobilen Anwendung zu aktivieren oder zu deaktivieren.

Wir haben festgestellt, dass nicht alle Städte Postleitzahlen haben, d.h. PLZs in einer richtigen Reihenfolge und einige der Postleitzahlen Codes einer Sequenz können zu einer Nachbarstadt gehören. Die Einführung des Stadttextfeldes versucht, dieses Problem zu umgehen. Entitäten und Spots haben zwei Felder für die Positionierung der Stadt. Eine Region, die ein Dropdown-Feld ist und die Spots mit einer Region (Stadt) verbindet. Und eine Stadt, die ein Textfeld ist, das bei allen Ansichten verwendet werden soll, mit denen die Benutzer interagieren. Dadurch wird sichergestellt, dass die Region nur ein Container ist und den Benutzern immer der korrekte Name der Stadt angezeigt wird.

<p align="center">
Region (Bildschirm anzeigen)
<br>
<img width="2000" 
src="
https://github.com/spotilike/wiki/assets/76701186/3077583e-c113-44c3-9963-203ed14f8650
">
<br>
<a href="
https://manager.spotilike.com/web/cities/6Rae5gMK02J7Vmn8hRzWYoj9kEOlqdGZ
">
https://manager.spotilike.com/web/cities/6Rae5gMK02J7Vmn8hRzWYoj9kEOlqdGZ
</a>
</p>

# Wie erstelle / bearbeite ich eine Region?

Zum Zeitpunkt der Erstellung dieses Dokuments können die Regionen an den meisten Stellen im Managerportal immer noch Städte genannt werden, aber das wird sich ändern, und wie bereits im Bildschirm Spot-Liste zu sehen ist, sind Ort (Stadt) und Region zwei separate Spalten. Region kann angeklickt werden, während der Ort nur ein Textname ist.

<p align="center">
<img width="2000" 
src="
https://github.com/spotilike/wiki/assets/76701186/25399cea-ff37-40d3-b4ab-22ef400069b4
">
<br>
**Spot (Listenbildschirm):** Ort (Stadt) und Region sind separate Spalten als Text bzw. Link.
</p>

Das Formular zum Erstellen einer neuen Region ist ziemlich einfach. Es nimmt den Namen der Region an.

Starten und Beenden von PLZ (zip Code) Werte, die in Zukunft entfernt werden können, da sie nicht viel Funktionalität hinzufügen, aber ziemlich kompliziert zu handhaben sind. Wir können die PLZ-Werte aus den Adressen der angeschlossenen Spots und Orte verwenden, wenn dies erforderlich ist, aber derzeit existiert die Funktion nicht.

<p align="center">
Allgemein - Erstellen / Bearbeiten einer Stadt (Formularbildschirm)
<br>
<img width="2000" 
src="
https://github.com/spotilike/wiki/assets/76701186/198018d8-ff3a-4a2b-9ec4-747099fbae7f
">
<br>
<a href="
https://manager.spotilike.com/web/cities/6Rae5gMK02J7Vmn8hRzWYoj9kEOlqdGZ/edit
">
https://manager.spotilike.com/web/cities/6Rae5gMK02J7Vmn8hRzWYoj9kEOlqdGZ/edit
</a>
</p>

Die Werte für Breitengrad, Längengrad und Radius (in Metern) sind die Positionswerte für die Region.

Das aktive Kontrollkästchen ist nützlich, um die Region für die mobilen Apps zu aktivieren und zu deaktivieren.