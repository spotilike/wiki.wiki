# Preiskonfiguration

Eine Preiskonfiguration ist eine Preisliste für die Dienste, für die spotilike den Kunden Gebühren berechnen kann. Spotilike bietet den Kunden viele Produkte an, und basierend auf den Bedingungen der Vereinbarungen können wir die Beträge verwalten, die den Kunden für jedes dieser Produkte in Rechnung gestellt werden müssen.

In der Abbildung unten sehen wir die Liste der Preiskonfigurationen, jede Preiskonfiguration heißt "PK - X", wobei X die Nummer ist, die automatisch zugewiesen und bei jedem erhöht wird Neue Preiskonfiguration. Wenn eine Preiskonfiguration keinen Wert für einen Kunden hat, wie die unteren drei Preiskonfigurationen im Screenshot, bedeutet dies, dass diese Preiskonfiguration nicht für einen bestimmten Kunden, sondern für eine Gruppe erstellt wird. Wir werden uns die Gruppen im späteren Abschnitt ansehen.

Eine Preiskonfiguration kann (unter Verwendung des roten Löschlogos) nur gelöscht werden, wenn ihr keine Rechnungspositionen und/oder Rechnungen beigefügt sind. Ein Beispiel für eine Rechnungsposition kann ein vom Benutzer gesammelter Stempel sein.

<p align="center">
Preiskonfigurationen (Listenbild)
<br>
<img width="1000" 
src="
https://github.com/spotilike/wiki/assets/76701186/ea5826f0-fc09-4d6c-a302-c84b4bc1e413
">
<br>
<a href="
https://manager.spotilike.com/web/price_configurations
">
https://manager.spotilike.com/web/price_configurations
</a>
</p>

Nehmen wir an, für den Kunden Wolfgang Klee haben wir eine Preiskonfiguration PK-4. Derzeit wird die Schaltfläche zum Löschen angezeigt. Sammelt ein Nutzer aber einen Stempel für eine Bonuskarte, die von Wolfgang Klee angeboten wird, legt das managerportal für diese Veranstaltung eine Rechnungsposition an, der für diese Veranstaltung zu berechnende Preis wird der Preiskonfiguration PK-4 entnommen. Die Rechnungsposition enthält viele Details, einschließlich eines Verweises auf die Preiskonfiguration. Da wir nun eine abrechenbare Position basierend auf der Preiskonfiguration PK-4 haben, sollten wir die Preiskonfiguration nicht löschen können. In diesem Fall können wir nur die Preiskonfiguration deaktivieren. Eine deaktivierte Preiskonfiguration wird für keine der zukünftigen Rechnungspositionen verwendet, ist aber weiterhin im Managerportal vorhanden, sodass sie für die Rechnungspositionen verwendet werden kann, die auf sie verweisen.

Wenn eine Preiskonfiguration aktualisiert wird, deaktiviert das managerportal die vorhandene Preiskonfiguration und ersetzt sie durch eine neue Preiskonfiguration mit den aktualisierten Werten. Dadurch wird sichergestellt, dass alle Rechnungspositionen, die zuvor erstellt wurden, gültig bleiben.

# Eine Preiskonfiguration im Detail:

Der Bildschirm zur Anzeige der Preiskonfiguration enthält den Informationsbereich und die Möglichkeit, die Preiskonfiguration in der oberen Leiste zu bearbeiten. Der hier gezeigte Teil des Screenshots zeigt alle Informationen für eine Preiskonfiguration.

Der Statuswert zeigt an, ob die Preiskonfiguration aktuell aktiv ist oder deaktiviert werden muss.

Die wiederkehrende Grundgebühr pro Kunde gibt an, welchen Betrag wir dem Kunden für die Nutzung unserer Dienste berechnen. Die Preiskonfiguration erfordert die monatlichen und jährlichen Preise, aber wir können angeben, ob wir monatlich oder jährlich berechnen möchten. Der entsprechende Betrag wird dann verwendet.

Die wiederkehrende Grundgebühr pro Spot verhält sich ähnlich wie der Preis für den Kunden. Dies ist der Betrag, der dem Kunden für jeden Platz in Rechnung gestellt wird.

Der Preis pro Deal ist der Betrag, der für jeden Deal, den der Kunde anbietet, berechnet werden muss. Wir können jedoch erwähnen, wie viele Instanzen enthalten sind. Wir berechnen nur die zusätzlichen Angebote.
Ähnlich wie bei den Deals-Preisen gibt es eine Preis pro Push-Benachrichtigung. Dieser Betrag wird nur berechnet, wenn die Anzahl der monatlich eingeschlossenen Instanzen überschritten wird.

Für Stempelkarten fällt eine wiederkehrende Grundgebühr pro Stempelkarte an, die monatlich oder jährlich erhoben werden kann. Diese Gebühr wird den Kunden in Rechnung gestellt, damit sie die Stempelkartenfunktionalität nutzen können. Darüber hinaus existiert der Preis pro Stempelkartendesign, der nur für die zusätzlichen Instanzen berechnet wird, wenn die Anzahl der enthaltenen Instanzen überschritten wird. Wenn ein Kunde eine neue Stempelkarte erfindet/erstellt, wird ihm dieser Betrag in Rechnung gestellt. Dieser Betrag wird pro Instanz berechnet.
Um die Möglichkeit/Erlaubnis zur Nutzung der Aktionsfunktion zu erhalten, muss ein Kunde die in der wiederkehrenden Grundgebühr pro Werbeaktion genannte Gebühr bezahlen. Es kann monatlich oder jährlich berechnet werden. Eine bestimmte Anzahl von Werbeaktionen (falls vorhanden) ist für einen Kunden kostenlos. Nach dieser Zahl berechnen wir die Gebühr pro Aktion. Wenn eine Aktion vom Kunden deaktiviert oder gelöscht wird, zählen wir sie trotzdem. Im Screenshot steht "Anzahl der monatlichen Instanzen enthalten", was falsch ist. Die korrekte Bezeichnung lautet "Anzahl der enthaltenen Instanzen".

Für die Plätze, damit ein Kunde die Orte-Funktion nutzen kann, muss er den vereinbarten Betrag haben. 

<p align="center">
Preiskonfiguration (Bildschirm) 
<br>
<img width="1000" 
src="
https://github.com/spotilike/wiki/assets/76701186/0f125126-b208-458d-afd8-18a201a8bbee
">
<br>
<a href="
https://manager.spotilike.com/web/price_configurations/MW4O57pRy9LYz2KGfg2gEAdxDmJw3okb
">
https://manager.spotilike.com/web/price_configurations/MW4O57pRy9LYz2KGfg2gEAdxDmJw3okb
</a>
</p>

# Wie erstellen Sie eine Preiskonfiguration?

Das Formular zur Erstellung der Preiskonfiguration wurde unten gezeigt. Im Gegensatz zu den anderen Formularen des Managerportals wird die Preiskonfiguration mit einem einseitigen Formular erstellt, das Abschnitte für jeden Artikel enthält und auch jede der Optionen beschreibt. 
Im Abschnitt "Preiskonfigurationsart" können Sie eine individuelle Preiskonfiguration für einen Kunden oder eine Preiskonfiguration für eine Gruppe erstellen. Es gibt Optionsfelder zur Auswahl der Gruppen- oder Kundenoption. Für jede dieser Optionen gibt es ein Dropdown-Menü, das die Liste aller verfügbaren Kunden oder aller verfügbaren Gruppen anzeigt.

Da das Formular viele Kontrollkästchen für die monatliche oder jährliche Verwendung der Beträge enthält, wird normalerweise eine der Optionen mit einem Kunden vereinbart. Der nächste Abschnitt "Zahlung im Allgemeinen" zeigt die "Monatliche | Jährliche" Optionen. Sie können diese Schaltflächen verwenden, um alle folgenden monatlichen oder jährlichen Kontrollkästchen zu aktivieren. Dies ist hilfreich, aber das Managerportal bietet auch die Flexibilität, monatlich für einen Dienst zu berechnen, der jährlich für einen anderen Dienst berechnet wird. 
Für einen Kunden gibt es eine "Wiederkehrende Grundgebühr/Kunde", die monatlich oder jährlich verrechnet wird. Dies ist die wiederkehrende Grundgebühr für den Kunden. Trotz der Auswahl eines der Preise sollten beim Anlegen einer Preiskonfiguration beide Werte eingegeben werden.
In ähnlicher Weise gibt es für einen Spot eine "wiederkehrende Grundgebühr / Spot", die monatlich oder jährlich berechnet wird. Der Betrag, der dem Kunden pro Spot in Rechnung gestellt wird. Trotz der Auswahl eines der Preise sollten beim Anlegen einer Preiskonfiguration beide Werte eingegeben werden.

Für die Deals gibt es einen "Preis pro Deal", der pro Instanz berechnet wird. Es gibt auch "Anzahl der Instanzen enthalten". Wenn diese Anzahl für den Kunden überschritten wird, können wir mit der Berechnung der zusätzlichen Angebote beginnen.  Wenn 5 Deals enthalten waren, wird dem Kunden der Betrag in Rechnung gestellt, wenn er den 6. Deal erstellt.

Im Abschnitt der Push-Benachrichtigungen können wir den "Preis pro Push-Benachrichtigung" angeben, dieser wird pro Instanz berechnet. Es sind auch eine Anzahl von monatlichen Instanzen enthalten, wenn der Kunde diese Anzahl überschreitet, wird er pro Instanz in Rechnung gestellt.
Im Bereich Stempelkarten geben wir zunächst die Monats- und Jahresgebühr an. Diese Gebühr wird den Kunden in Rechnung gestellt, damit sie die Stempelkartenfunktion nutzen können. Dann gibt es einen "Preis pro Stempelkartendesign" und eine Zahl "Anzahl der Instanzen enthalten", wenn ein Kunde eine neue Stempelkarte erfindet/erstellt, wird ihm dieser Betrag in Rechnung gestellt. Dieser Betrag wird pro Instanz berechnet. Am Ende dieses Abschnitts gibt es "Preis pro Briefmarke" und die Anzahl der monatlichen Instanzen enthalten, diese Gebühr wird pro Briefmarke erhoben. Ein Kunde erhält eine bestimmte Anzahl von kostenlosen Briefmarken pro Monat. Bei Überschreitung dieser Anzahl berechnen wir die zusätzlichen Stempel.

Für die Aktionen gibt es eine wiederkehrende Grundgebühr / Aktion, die wiederum entweder monatlich oder jährlich berechnet wird.  Um die Möglichkeit/Erlaubnis zur Nutzung der Werbefunktion zu erhalten, muss ein Kunde diese Gebühr bezahlen. Die Werte Preis pro Aktion und Anzahl der enthaltenen Instanzen müssen ebenfalls angegeben werden. Eine bestimmte Anzahl von Werbeaktionen (falls vorhanden) ist für einen Kunden kostenlos. Nach dieser Zahl berechnen wir die Gebühr pro Aktion. Wenn eine Aktion vom Kunden deaktiviert oder gelöscht wird, zählen wir sie trotzdem.

Der letzte Abschnitt des Preiskonfigurationsformulars ist Orte. Es gibt eine wiederkehrende Grundgebühr / Platz. Es kann monatlich oder jährlich bezahlt werden. Damit ein Kunde die Orte-Funktion nutzen kann, muss er diesen Betrag bezahlen.

<p align="center">
Preiskonfiguration anlegen / bearbeiten (Formularbild)
<br>
<img width="2000" 
src="
https://github.com/spotilike/wiki/assets/76701186/c4c38025-e3dc-43a8-872e-d39f724ef2f3
">
<br>
<a href="
https://manager.spotilike.com/web/price_configurations/new
">
https://manager.spotilike.com/web/price_configurations/new
</a>
</p>

