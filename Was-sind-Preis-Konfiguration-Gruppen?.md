# Preis Konfiguration Gruppen

Der Hauptzweck der Preiskonfigurationsgruppen besteht darin, die Preiskonfigurationen zu erstellen, die auf verschiedene Kunden angewendet werden können. Dies löst das Problem, für jeden Kunden individuelle Preiskonfigurationen erstellen zu müssen. Es besteht jedoch weiterhin die Flexibilität, individuelle Preiskonfigurationen für Kunden zu erstellen, wenn dies erforderlich ist.

Im folgenden Beispiel haben wir zwei Preiskonfigurationen. Einer von ihnen hat einen "Allgemein" -Aufkleber daneben. Dies sagt uns, dass die Preiskonfiguration mit dem Namen "General Group" ist eine Preiskonfiguration vom Typ Allgemein. Die allgemeinen Preiskonfigurationen gelten für alle Kunden, für die wir keine dedizierte Preiskonfiguration haben und die keiner bestimmten Gruppe angehören. Die allgemeine Preiskonfigurationsgruppe fungiert als Standardgruppe für die Preisgestaltung. Die Preiskonfiguration "PK - 3" ist an die Gruppe Allgemein angehängt. Diese Preiskonfiguration fungiert als Standardpreiskonfiguration beim Erstellen von Rechnungspositionen für alle Kunden, die keine dedizierten Preiskonfigurationen haben oder keiner anderen Gruppe angehören.

<p align="center">
Preiskonfigurationsgruppen (Listenbild)
<br>
<img width="1000" 
src="
https://github.com/spotilike/wiki/assets/76701186/cb8e9a6a-2916-4a21-9a45-f54366906188
">
<br>
<a href="
https://manager.spotilike.com/web/price_configuration_groups
">
https://manager.spotilike.com/web/price_configuration_groups
</a>
</p>

Für dieses Beispiel wurde eine weitere Gruppe erstellt, die "spotilike Sponsored" genannt wird. Nehmen wir an, es gibt einige Kunden, die von spotilike gesponsert werden und Sonderpreise angeboten bekommen, die in der Preiskonfiguration "PK - 5" konfiguriert sind. Wir können diese Kunden zu dieser Gruppe hinzufügen. In der Spalte "Anzahl der Mitglieder" wird die Anzahl der Kunden angezeigt, die sich derzeit in dieser Gruppe befinden. Für General Group wird keine Nummer angezeigt, da alle übrigen Kunden zu dieser Gruppe gehören. 

# Eine Preiskonfigurationsgruppe im Detail:

## Allgemeine Preiskonfigurationsgruppe:

In der Abbildung unten sehen wir eine allgemeine Preiskonfigurationsgruppe mit dem Namen "Allgemeine Gruppe". Es hat auch eine Beschreibung und einen Status, der im Informationsblock angezeigt wird. Dieser Gruppe ist die Preiskonfiguration "PK - 3" zugeordnet. Wenn eine Gruppe nichte einer Konfiguration können wir eine neue erstellen, indem wir die Schaltfläche Preis Konfiguration in der oberen Leiste verwenden.

Unterhalb des Informationsblocks wird eine Liste der Mitglieder (Mitglieder) Kunden angezeigt. Alle Kunden, die keiner bestimmten Gruppe angehören und keine dedizierte Preiskonfiguration haben, gehören zu einer allgemeinen Gruppe.

<p align="center">
Allgemein - Preiskonfigurationsgruppe (Ansicht anzeigen)
<br>
<img width="1000" 
src="
https://github.com/spotilike/wiki/assets/76701186/6ad3cb89-48da-439f-b122-e08b15bce505
">
<br>
<a href="
https://manager.spotilike.com/web/price_configuration_groups/05qQNXRlKEr4PvYzfqaMBwgom6byL8zJ
">
https://manager.spotilike.com/web/price_configuration_groups/05qQNXRlKEr4PvYzfqaMBwgom6byL8zJ
</a>
</p>

Nicht allgemeine Preiskonfigurationsgruppe:

In der nicht-allgemeinen Preiskonfigurationsgruppe sehen Sie, dass es zwei Listen gibt. Einer ist "Mitglieder" und der andere ist "Mitglieder hinzufuegen".

In der Mitgliederliste werden alle Kunden angezeigt, die Teil der aktuellen Preiskonfigurationsgruppe sind. Es gibt eine Schaltfläche "Entfernen" (Löschen) neben jedem Mitglied der Gruppe, es kann be wird verwendet, um Mitglieder zu entfernen.

In der Liste Mitglieder hinzufügen werden alle verbleibenden Kunden angezeigt. Neben jedem Kunden befindet sich eine Schaltfläche zum Hinzufügen, mit der diese Kunden zur aktuellen Gruppe hinzugefügt werden können.

In diesem Beispiel sehen wir, dass der Kunde spotilike GmbH in die Gruppe "spotilike Sponsored" aufgenommen wird, was bedeutet, dass spotilike GmbH nach der Preiskonfiguration "PK - 5" abgerechnet wird.

<p align="center">
Nicht allgemein - Preiskonfigurationsgruppe (Ansicht anzeigen)
<br>
<img width="1000" 
src="
https://github.com/spotilike/wiki/assets/76701186/128067f4-d569-4af7-89bd-60e521942f97
">
<br>
<a href="
https://manager.spotilike.com/web/price_configuration_groups/3PXA2OGdzxYoknZXf2veK5ZByEVj8gQm 
">
https://manager.spotilike.com/web/price_configuration_groups/3PXA2OGdzxYoknZXf2veK5ZByEVj8gQm 
</a>
</p>

# Wie erstelle ich eine neue Preiskonfigurationsgruppe?

Das Formular zum Erstellen oder Bearbeiten einer Preiskonfigurationsgruppe ist relativ einfach. Eine Preiskonfigurationsgruppe hat einen Textnamen und eine Beschreibung. Es kann sich entweder um eine allgemeine Preiskonfigurationsgruppe oder eine nicht allgemeine Preiskonfigurationsgruppe handeln.

Es kann jeweils nur eine allgemeine Preiskonfigurationsgruppe vorhanden sein. Also, wenn Sie eine neue allgemeine Preiskonfigurationsgruppe erstellen, wird die vorherige deaktiviert. Dadurch wird sichergestellt, dass es keinen Konflikt zwischen der allgemeinen Preiskonfiguration gibt, die auf die Kunden angewendet werden muss. Eine Preiskonfigurationsgruppe kann auch manuell deaktiviert werden.

Sowohl Aktiv (aktiv) als auch Allgemein sind Kontrollkästchen und standardmäßig deaktiviert. 

<p align="center">
Preiskonfigurationsgruppe anlegen / bearbeiten (Formularbild)
<br>
<img width="1000" 
src="
https://github.com/spotilike/wiki/assets/76701186/ee8287f4-afed-4c2e-9191-0b259c24ec43
">
<br>
<a href="
https://manager.spotilike.com/web/price_configuration_groups/new
">
https://manager.spotilike.com/web/price_configuration_groups/new
</a>
</p>
