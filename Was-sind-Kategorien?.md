# Kategorien

Der Hauptzweck der spotilike Kategorien besteht darin, die Spots nach ihrem Typ zu kategorisieren. Da die Anzahl der Plätze im Managerportal weiter wächst, wird es immer schwieriger, diese nicht nur auf der Managerportalseite, sondern auch auf der Seite des Benutzers zu verwalten. Einem Benutzer eine lange Liste von Spots ohne jegliche Unterscheidung zu zeigen, würde zu einer schlechten Benutzererfahrung führen. Außerdem wäre es extrem schwierig zu navigieren zwischen der Spot-Liste. 

<p align="center">
Kategorien (Listenbild)
<br>
<img width="2000" 
src="
https://github.com/spotilike/wiki/assets/76701186/dacd13f1-2544-4e4d-b65b-9571a3fb47f1
">
<br>
<a href="
https://manager.spotilike.com/web/categories
">
https://manager.spotilike.com/web/categories
</a>
</p>

Managerportal-Kategorien lösen nicht nur viele Probleme für uns, sondern bieten uns auch Chancen. Z.B. können wir das Interesse der Nutzer anhand ihrer Aktivität und Interaktion mit den verschiedenen Spots und Deals in der spotilike Anwendung ableiten.

Unten sehen Sie einen Screenshot, der die Liste einiger Kategorien zeigt, die vom Managerportal unterstützt werden. Die Details einer Kategorie werden in den kommenden Abschnitten besprochen.

# Eine Kategorie im Detail:

Auf dem dargestellten Bildschirm der Kategorie werden im Gegensatz zu den anderen Bildschirmen nicht viele Informationen angezeigt. Auf den meisten Bildschirmen gibt es in der Regel einen Informationsbereich, der hier fehlt. In jedem Fall werden die Informationen zu einer Kategorie bereits in der Listenansicht angezeigt. In den ersten beiden Spalten sehen wir den Namen und die Kennung. Die nächsten vier Spalten listeten lediglich auf, ob die Symbole dieser Typen für die Kategorie existierten oder nicht. "Anzahl der Spots" zeigt die Anzahl der Spots die zu der Kategorie gehören. Die "Anzahl der Spot-Bilder" zeigt die Anzahl der an diese Kategorie angehängten Dateien an. Details zu den Dateien werden im Abschnitt "Was ist eine Datei?" erläutert. Kapitel.

Für jede Kategorie können wir die Liste der Spots, die zu dieser Kategorie gehören, im Kategorie-Show-Bildschirm sehen. Diese Kategorien werden auch verwendet, um die Angebote in Kategorien innerhalb der spotilike mobilen Anwendung zu unterteilen. Das "Suchsymbol" der Kategorien wird auf dem Deals-Bildschirm der mobilen Anwendung verwendet.

<p align="center">
<img width="500" 
src="
https://github.com/spotilike/wiki/assets/76701186/d5ee9250-9c14-4902-a372-2968d0890592
">
<br>
App > Angebote
</p>

<p align="center">
Kategorie (Bildschirm anzeigen)
<br>
<img width="2000" 
src="
https://github.com/spotilike/wiki/assets/76701186/601c888e-4928-4bc4-b2f3-b567b85ca05c
">
<br>
<a href="
https://manager.spotilike.com/web/categories/RDbd7kOKjlrmEPnEtOD3XZgwa8qyM9Vz
">
https://manager.spotilike.com/web/categories/RDbd7kOKjlrmEPnEtOD3XZgwa8qyM9Vz
</a>
</p>

# Wie erstelle / bearbeite ich eine Kategorie?

Das Formular zum Erstellen oder Bearbeiten einer Kategorie ist sehr einfach. Es besteht aus zwei Registerkarten, die Allgemein und Symbole sind.

Im ersten Teil des Formulars geben wir den Namen, einen alternativen Namen für Android und die Kennung an. Der alternative Name für das Android-Feld wird benötigt, damit in der Android-Anwendung die Namen der Kategorien korrekt angezeigt werden. Da die Android-Geräte in verschiedenen Bildschirmgrößen, Bildschirmzoomwerten und Textgrößen erhältlich sind. Es wird unvermeidlich, die Kategorienamen korrekt anzuzeigen, wenn sie nicht zum ausgewiesener Raum. Wenn die Kategorienamen in zwei Zeilen aufgeteilt werden müssen. Das Wort sollte an der richtigen Stelle brechen. Wir haben dieses Problem gelöst, indem wir Bindestriche im Titel hinzugefügt haben. Wenn ein alternativer Titel bereitgestellt wird, verwendet die Android-Anwendung diesen Wert und die Aufteilung ist am Bindestrich unten. Wenn mehrere Bindestriche angegeben werden, wird nur der erste Bindestrich zum Umbrechen verwendet und der Rest wird verworfen. Darüber hinaus berücksichtigt die Android-Anwendung in der aktuellen Implementierung den Bindestrich nur, wenn der Bindestrich entweder das 6. Zeichen des Kategorienamens oder größer ist.

<p align="center">
Allgemein - Erstellen / Bearbeiten einer Kategorie (Formularbildschirm)
<br>
<img width="2000" 
src="
https://github.com/spotilike/wiki/assets/76701186/ad4ff5b0-16d6-4f8b-a86b-4f02c703c9f5
">
<br>
<a href="
https://manager.spotilike.com/web/categories/RDbd7kOKjlrmEPnEtOD3XZgwa8qyM9Vz/edit
">
https://manager.spotilike.com/web/categories/RDbd7kOKjlrmEPnEtOD3XZgwa8qyM9Vz/edit
</a>
</p>

Im zweiten Abschnitt des Formulars können wir die Symbole der Kategorien hochladen. Es gibt vier Arten von Symbolen. Wir haben bereits die Verwendung des "Such-Icons" gesehen. Dieses Symbol wird in der spotilike mobilen Anwendung im Deals-Bildschirm verwendet, um die Deals unter der entsprechenden Kategorie zu kategorisieren. Die anderen drei Symbole dienen zur Anzeige auf den Kartenansichten innerhalb der spotilike-Anwendung. Das "Kartensymbol" fungiert als Standardsymbol für den Spot, wenn der Spot in der Kartenansicht angezeigt wird. Die anderen beiden Symbole fungieren als Varianten des Kartensymbols. Dies sind "Bonuskartensymbol" (Bonuskartensymbol) und "Deals-Symbol" (Deals-Symbol). Wenn beide Symbole Das Bonuskartensymbol hat Vorrang vor dem Deals-Symbol. Innerhalb der App werden diese Symbole nur verwendet, wenn der Spot auch die Bonuskarten und Angebote enthält. Wenn ein Spot beispielsweise Deals enthält, wird in der Kartenansicht das Deals-Variantensymbol angezeigt. Wenn ein Platz Bonuskarten(n) enthält, wird das Symbol für die Bonuskartenvariante angezeigt. Falls ein Spot beides, die Bonuskarte(n) und die Deal(s) hat, wird das Bonuskarten-Variantensymbol angezeigt.

<p align="center">
<img width="500" 
src="
https://github.com/spotilike/wiki/assets/76701186/77756fe1-bba0-4571-9b93-a361502ce503
">
<br>
App > Karte (Kartenansicht)
</p>

<p align="center">
Icons - Erstellen / Bearbeiten einer Kategorie (Formular-Screen)
<br>
<img width="2000" 
src="
https://github.com/spotilike/wiki/assets/76701186/63d8248a-af65-4188-9655-cfd10dd0ea52
">
<br>
<a href="
https://manager.spotilike.com/web/categories/RDbd7kOKjlrmEPnEtOD3XZgwa8qyM9Vz/edit
">
https://manager.spotilike.com/web/categories/RDbd7kOKjlrmEPnEtOD3XZgwa8qyM9Vz/edit
</a>
</p>

Die Verwendung von Variantensymbolen in der Kartenansicht erleichtert es den Endbenutzern, die Spots zu finden, die eine Bonuskartenstempelsammlung anbieten, indem sie ihre gewünschten Standorte in der spotilike Kartenansicht durchsuchen.

