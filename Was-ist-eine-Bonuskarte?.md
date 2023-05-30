# Bonuskarte

Um Kunden für ihre Treue zu belohnen und einen Anreiz für ihre Wiederholungsbesuche zu schaffen, verwenden die Geschäfte oft Bonuskarten. Eine Bonuskarte enthält die Aufzeichnung der Besuche eines Kunden in einem Geschäft. Normalerweise hat eine Bonuskarte die Details des Shops und die Belohnung darauf geschrieben. Darüber hinaus enthält es auch Orte, an denen der Shop bei jedem Besuch seinen Stempel aufdrückt. Wenn alle Plätze auf der Bonuskarte abgestempelt sind, kann die Bonuskarte eingelöst werden. Mit der Einlösung der Bonuskarte kann der Kunde das Angebot erhalten, das auf der Bonuskarte angegeben ist. Spotilike wirkt wie eine Brieftasche mit Bonuskarten für die Spots, die die Benutzer besuchen. Es macht es einfacher, um verschiedene Bonuskarten an einem Ort in der spotilike App zu verfolgen, damit Benutzer ihre Bonuskarten nie vergessen und sich keine Sorgen machen müssen, verschiedene physische Karten zu tragen.

In der spotilike App können Nutzer Stempel für verschiedene Bonuskarten sammeln. Das Bild der Bonuskartenansicht zeigt die Bonuskarte eines Ortes namens Pizzeria & Ristorante Franco. Es gibt verschiedene Kreise in der Karte, die die Gesamtzahl der Briefmarken darstellen, die gesammelt werden müssen, um das präsentierte Angebot einzulösen. In diesem Screenshot hat der Benutzer einen Stempel gesammelt. Wenn alle Stempel gesammelt worden sind, wird unterhalb der Stempel die Option zum Einlösen (Einloesen) angezeigt.  Die Sammlung von Briefmarken erfolgt durch Scannen von QR-Codes an den Stellen.

<p align="center">
Bonuskarten-Ansicht
<br>
<img width="500" 
src="
https://github.com/spotilike/wiki/assets/76701186/7dc8d4d5-0c16-4c8a-9ef9-b1f686fbc73b
">
<br>
spotilike App > Bonuskarten > Pizzeria & Ristorante Franco
</p>

Das Managerportal zeigt die Liste der Bonuskarten in der Ansicht Alle Bonuskarte an. Eine interessante Sache, die in der Liste zu beachten ist, ist, dass für Spots auch der Name der Stadt erwähnt wird. Und für einige Bonuskarten werden mehrere Spots angezeigt. Dieszeigt, dass eine Bonuskarte kann an mehrere SP angeschlossen werdenOTS eines Kunden. Manchmal gibt es mehrere Franchises desselben Kunden in verschiedenen Städten oder Gebieten derselben Stadt. Diese Franchises könnten an separaten Stellen im Managerportal aufgeführt werden. Wenn eine Bonuskarte mit mehreren Spots verbunden ist, können Benutzer ihre Bonuskarte von jedem dieser Spots abstempeln lassen.

<p align="center">
Bonuskarten (Listenbildschirm)
<br>
<img width="2000" 
src="
https://github.com/spotilike/wiki/assets/76701186/648083cc-32d8-49a5-b247-e78a07a9101a
">
<br>
<a href="
https://manager.spotilike.com/web/discount_cards
">
https://manager.spotilike.com/web/discount_cards
</a>
</p>

# Eine Bonuskarte im Detail:

Es gibt viele Informationen, die auf dem Show-Bildschirm einer Bonuskarte angezeigt werden. Lassen Sie uns jeden Abschnitt durchgehen und beschreiben, dass es dort ist. 

Im Topper werden fünf Tasten angezeigt. Die erste Schaltfläche ist die Schaltfläche Bearbeiten. Der Statistiken-Button zeigt die Statistiken der Bonuskarte im Detail an. Die dritte Schaltfläche ist die Schaltfläche zum Ein- und Ausblenden der Bonuskarte im Dashboard. Der nächste Button ist "Bonuskarten Mit Spots verbinden", er dient zum Verbinden einer Bonuskarte mit Spots. Die letzte Taste ist Log, die die Liste der Protokolle der Briefmarken anzeigt, die von Benutzern dieser Bonuskarte gesammelt wurden. Die Art des Stempels, der Ort, die Uhrzeit und die Bonuskartenkennung des Benutzers werden in den Protokollen angezeigt.

Der nächste Abschnitt zeigt die Informationen der Bonuskarte, einschließlich Name, alternativer Titel, Slogan usw. Wir werden uns diese Felder im Abschnitt zum Erstellen und Bearbeiten einer Bonuskarte ansehen. Wir sollten jedoch erklären, dass der alternative Titel erforderlich ist, um den Fall für die Bonuskarten zu behandeln, wenn sie mit mehr als einem Ort verbunden sind.

<p align="center">
Bonuskarte (Bildschirm anzeigen)
<br>
<img width="2000" 
src="
https://github.com/spotilike/wiki/assets/76701186/fa72ba27-240e-4b1b-ba0b-41a19076980d
">
<br>
<a href="
https://manager.spotilike.com/web/discount_cards/XPQ6zERq9KbGZN7os5NDmw7VM2Lao1Yk
">
https://manager.spotilike.com/web/discount_cards/XPQ6zERq9KbGZN7os5NDmw7VM2Lao1Yk
</a>
</p>

Wenn eine Bonuskarte nur mit einem Punkt verbunden ist. Die Bonuskarte verwendet den Titel des Spots als Titel für die Bonuskarte, aber wenn eine Bonuskarte mit mehreren Spots verbunden ist, wird der alternative Titel als Titel der Bonuskarte verwendet, wo immer er benötigt wird.

Die Statistik zeigt die Gesamtzahl der Briefmarken, die für diese spezielle Bonuskarte gesammelt wurden. Weitere Statistiken führt uns zum detaillierten Statistikbildschirm, der alle Statistiken anzeigt. Der Logo-Abschnitt zeigt das Logobild für die Bonuskarte, falls vorhanden.

Darunter sehen wir die Abschnitte, die die QR-Codes enthalten. Das Managerportal verfügt über insgesamt fünf Arten von QR-Codes: initial, scan, cash, multi, once. Ihre Verwendung kann in der check_qr_code Methode gesehen werden. Es gibt drei Arten von QR-Codes, die auf diesem Bildschirm angezeigt werden: Akquise (auch Initiale genannt), Bonus-Stempel (auch Scan genannt) und Einloese-Stempel (auch Bargeld genannt). Wenn eine Bonuskarte nur mit einem Punkt verbunden ist (was im obigen Screenshot der Fall ist), werden drei QR-Codes angezeigt. Wenn eine Bonuskarte mit zwei Spots verbunden ist, werden zwei Sätze von QR-Codes angezeigt, einer für jeden Spot. Insgesamt wird es also sechs QR-Codes geben. Kurz gesagt, die einfache Formel lautet 

<p align="center">
N angeschlossene Spots = 3 x N QR-Codes
</p>

Die Bonus-Stempel und Einloese-Stempel QR-Codes können als PDF-Dateien heruntergeladen werden. Außerdem gibt es eine Möglichkeit zur Aktualisierung des Bonus-Stempel QR-Codes. Die Reihenfolge, in der die QR-Codes angezeigt werden, ist von der ältesten zur neuesten, wenn Sie also den Bonus-Stempel QR-Code für einen Spot aktualisieren, wird er möglicherweise nach rechts (Ende) von den QR-Codes für diesen Spot verschoben.

Der Akquise-Stempel QR-Code ist vom Typ initial. Wenn ein Benutzer keine Bonuskarte für einen Platz hat. Nach dem Scannen dieses QR-Codes erhalten sie die Bonuskarte. Ihre Bonuskarte zeigt auch einen Stempel, der bereits darauf gestempelt ist.

Der Bonus-Stempel QR-Code ist vom Typ Scan. Dies ist der am häufigsten verwendete QR-Code für eine Bonuskarte. Die meisten Spots präsentieren diesen QR-Code den Benutzern, wenn sie die Rechnung bezahlt haben und die Briefmarke abholen möchten. Jeder Scan dieser Art von Bonuskarten-QR-Code gibt Benutzern einen einzigen Stempel auf ihrer Karte. Wenn ein Benutzer zuvor keine Bonuskarte hat, erhält er beim Scannen dieser Art von QR-Code eine Karte mit seinem ersten Stempel, der darauf gesammelt wurde. 

Einloese-Stempel QR-Code ist vom Typ Bargeld. Dies wird für die Einlösung der Bonuskarte beim Sammeln aller Briefmarken verwendet. Benutzer können ihre Bonuskarten einlösen, wenn sie alle Stempel auf ihrer Bonuskarte erfolgreich gesammelt haben. Die mobilen Anwendungen zeigen den Einlösungsknopf an, wenn der Benutzer alle Stempel einer Bonuskarte gesammelt hat. Nach Anklicken dieses Buttons wird der Nutzer aufgefordert, den Einloese-Stempel QR-Code zur Einlösung des Bonuskartenangebots zu scannen.

# Wie erstelle/bearbeite ich eine Bonuskarte?

Eine Bonuskarte kann mit dem Formular erstellt werden, das in den Screenshots gezeigt wurde. Im ersten Schritt Allgemein gibt es Textfelder und Textfelder für Textinformationen wie Name (erforderlich), Beschreibung, Slogan und Haftungsausschluss. Das letzte Feld ist ein Dropdown-Menü, in dem wir den Kunden auswählen können, zu dem diese Bonuskarte gehört, die wir erstellen oder bearbeiten.

<p align="center">
Allgemein - Bonuskarte erstellen / bearbeiten (Formularbildschirm)
<br>
<img width="2000" 
src="
https://github.com/spotilike/wiki/assets/76701186/6748d181-a65c-4998-8aef-ec962e0077ab
">
<br>
<a href="
https://manager.spotilike.com/web/discount_cards/new
">
https://manager.spotilike.com/web/discount_cards/new
</a>
</p>

Der nächste Schritt heißt Einstellungen. Es enthält insgesamt sechs Felder. Die ersten drei Felder sind Zahlenfelder und die letzten drei Felder sind Kontrollkästchen. Im Feld "Anzahl Der Stempel" wird ein Wert zwischen 3 and 20 kann gegeben werden. Es ist ein obligatorisches Feld. Das Feld Anzahl der Stempel definiert, wie viele Stempel auf der Bonuskarte der Benutzer angezeigt werden. Wenn eine Bonuskarte 3 Stempel hat, müssen die Benutzer drei Herzen in der App sammeln, bevor sie die Bonuskarte einlösen können. Im Feld 'Moegliche Stempel pro Tag' kann ein Wert zwischen 1 und 20 eingegeben werden. Es ist auch ein Pflichtfeld. Es begrenzt, wie viele Briefmarken von den Benutzern an einem einzigen Tag gesammelt werden können. Ein Spot möchte nun, dass seine Benutzer mehr als 3 Briefmarken an einem einzigen Tag sammeln, damit sie diesen Wert auf 3 setzen können, um diese Anforderung zu gewährleisten. Das Feld "Moegliche Bonusstempel" nimmt eine Zahl zwischen 1 und 10 an. Es ist die Anzahl der erlaubten Belohnungsstempel, die die Benutzer für diese Bonuskarte verwenden können. Die Benutzer können kostenlose Stempel erwerben, indem sie die Bonuscodes ihrer Freunde in den Empfehlen Popup-Bildschirm in der spotilike mobilen Anwendung eingeben. Um den kostenlosen Bonusstempel zu verwenden, können sie die Bonuskarte öffnen, für die sie den belohnten Bonusstempel verwenden möchten und auf einen nicht abgeholten Stempel klicken und die Option zur kostenlosen Verwendung auswählen. Stempel. Das nächste Feld im Bildschirm Einstellungen ist das Kontrollkästchen 'Stunden-Limit deaktivieren'. Standardmäßig wird ein Stundenlimit angewendet, was bedeutet, dass nur ein Stempel pro Stunde und Spot von den Nutzern gesammelt werden können. Wenn dieses Kontrollkästchen aktiviert ist, können wir das Stundenlimit „ausser Kraft setzen“ und Benutzern erlauben, mehr als einen Stempel pro Stunde zu sammeln, sofern andere Kriterien dies zulassen. Das Feld "Stempel Pro Tag Limit deaktivieren" funktioniert ähnlich wie das Stundenlimit. Ein wesentlicher Unterschied besteht darin, dass wir die Anzahl der möglichen Stempel pro Tag in das vorherige Textfeld eingeben können. Das letzte Kontrollkästchen in diesem Abschnitt ist "Auf der Startseite anzeigen". Dieses Kontrollkästchen wird verwendet, um die aktuelle Bonuskarte auf dem Dashboard-Bildschirm anzuzeigen.

<p align="center">
Einstellungen - Bonuskarte erstellen / bearbeiten (Formularbildschirm)
<br>
<img width="2000" 
src="
https://github.com/spotilike/wiki/assets/76701186/203fb02e-2ec4-46ee-a3d6-4122f9fd6629
">
<br>
<a href="
https://manager.spotilike.com/web/discount_cards/new
">
https://manager.spotilike.com/web/discount_cards/new
</a>
</p>

<p align="center">
Sammeln Sie einen kostenlosen
<br>
<img width="500" 
src="
https://github.com/spotilike/wiki/assets/76701186/998d7a30-ec09-45db-b3cd-b92c5a8c06b3
">
<br>
App &gt; Bonuskarten &gt; Empfehlen &gt; Bonuscode des Freundes eingeben &gt; Code einlösen
</p>

<p align="center">
Verwenden Sie einen kostenlosen
<br>
<img width="500" 
src="
https://github.com/spotilike/wiki/assets/76701186/71cbe9a1-ce3b-4414-a4de-774dffeee21c
">
<br>
App &gt; Bonuskarten &gt; select a bonus card &gt; select an uncollected stamp &gt; Kostenlosen Gratis-Stempel verwenden
</p>

Der dritte und letzte Schritt des Formulars heißt Multi Spot Information. In diesem Schritt können wir ein Logobild und den Namen (notwendig) administrieren. Das Logobild und der hier eingetragene Name werden nur verwendet, wenn die Bonuskarte mit mehreren Spots verbunden ist. Wenn die Bonuskarte mit einem einzelnen Spot verbunden ist, werden der Spotname und das Logo verwendet. Das Feld Name wird an anderen Stellen des Projekts auch als benutzerdefinierter Titel oder alternativer Titel bezeichnet. 

<p align="center">
Multi Spot Information - Bonuskarte erstellen / bearbeiten (Formularbildschirm)
<br>
<img width="2000" 
src="
https://github.com/spotilike/wiki/assets/76701186/343e79ce-e940-4642-938f-c4a558ea2193
">
<br>
<a href="
https://manager.spotilike.com/web/discount_cards/new
">
https://manager.spotilike.com/web/discount_cards/new
</a>
</p>
