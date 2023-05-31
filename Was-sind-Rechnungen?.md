# Rechnungen

Die Fakturierungsfunktion des spotilike managerportals ermöglicht es Administratoren, die Abrechnung zu verwalten und Rechnungen für die Kunden zu erstellen. Basierend auf der Preiskonfiguration, die für einen Kunden gilt, und den Leistungen, die er in einer bestimmten Dauer in Anspruch genommen hat, kann die Rechnung generiert werden. In diesem Abschnitt werden wir die Rechnungsfunktion im Detail besprechen und uns auch Beispielrechnungen ansehen.

### Hinweis: 
Die Preiskonfigurationsfunktion wurde kürzlich aktualisiert, da die Rechnungsfunktion von Preiskonfigurationen abhängt und derzeit Änderungen erfährt.

Die Administratoren sehen im Managerportal den Navigationspunkt "Rechnungen", der drei Optionen enthält: "Neue Rechnung anlegen", "Alle Rechnungen" und "Preiskonfigurationen". Die Preiskonfiguration wird unter dem Navigationspunkt rechnungen platziert, da die Rechnungen stark von den Preiskonfigurationen abhängen.

Unten ist der Screenshot (aus dem Testsystem), der die Liste aller Rechnungen zeigt. Dieser Bildschirm ist nützlich, um alle Rechnungen zu betrachten, die wir durchsuchen und eine bestimmte Rechnung finden können.

<p align="center">
Alle Rechnungen (Listenbild)
<br>
<img width="1000" 
src="
https://github.com/spotilike/wiki/assets/76701186/475033d3-86be-449f-8db0-5e24e2ae6729
">
<br>
<a href="
https://manager.spotilike.com/web/invoices
">
https://manager.spotilike.com/web/invoices
</a>
</p>

# Kundenrechnungen:

Der Bildschirm Debitorenrechnungen ähnelt dem Bildschirm, auf dem alle Rechnungen angezeigt werden. Dieser Bildschirm ist nützlich, um alle Rechnungen anzuzeigen, die sich auf einen bestimmten Kunden beziehen. Irgendwann, wenn wir uns entscheiden,e, um den Kunden die Rechnungen zu zeigen. Wir können diesen Bildschirm für die Kunden sichtbar machen, so dass sie die Details jeder ihrer Rechnungen an einem Ort sehen können. Im Moment ist dieser Bildschirm nur für die Administratoren sichtbar.

<p align="center">
Kundenrechnungen (Listenbild)
<br>
<img width="1000" 
src="
https://github.com/spotilike/wiki/assets/76701186/8e85d9e3-10c3-4fda-a8d1-c0dba40574e3
">
<br>
<a href="
https://manager.spotilike.com/web/customers/4G3bMAPRKydBnrokh0rz5q6Zlv20jJ79/invoices
">
https://manager.spotilike.com/web/customers/4G3bMAPRKydBnrokh0rz5q6Zlv20jJ79/invoices
</a>
</p>

# Eine Rechnung im Detail:

Unten ist ein Screenshot für eine Rechnung (aus dem Testsystem). In der oberen Leiste sehen wir den Namen des Kunden (spotilike GmbH), für den diese Rechnung erstellt wurde. Es gibt auch zwei Schaltflächen, "Als Bezahlt Markieren" und "Als PDF Exportieren" (als PDF exportieren).

Administratoren können die Rechnung als PDF exportieren und an den Kunden senden. Sobald der Betrag vom Kunden eingegangen ist, können die Administratoren die Rechnung mit der Schaltfläche in der oberen Leiste als bezahlt markieren.

Im Informationsbereich sehen wir das Rechnungscode, Rechnungsmonat und Rechnungsjahr. Wir können auch den Gesamtbetrag und den Status der Zahlung sehen. Bei der individuellen Rechnung sehen wir auch einen Artikel, der besagt, dass es sich bei der Rechnung um eine Einzelrechnung handelt.

<p align="center">
Rechnung (Bildschirm anzeigen)
<br>
<img width="1000" 
src="
https://github.com/spotilike/wiki/assets/76701186/1ea6f47b-0bd5-4d95-beea-a790974893c2
">
<br>
<a href="
https://manager.spotilike.com/web/customers/4G3bMAPRKydBnrokh0rz5q6Zlv20jJ79/invoices/9jym2JlOMEWQ6Nm4tnGLePr5p4wXnR1A
">
https://manager.spotilike.com/web/customers/4G3bMAPRKydBnrokh0rz5q6Zlv20jJ79/invoices/9jym2JlOMEWQ6Nm4tnGLePr5p4wXnR1A
</a>
</p>

Eine Einzelrechnung kann auch als manuelle Rechnung bezeichnet werden. Zum Zeitpunkt der Erstellung einer Rechnung können die Administratoren den Betrag und Details zum Betrag manuell eingeben und die Rechnung manuell erstellen, werden wir uns später eine einzelne Rechnung ansehen.

# Was sind Rechnungspositionen?

Im Screenshot einer Rechnung unter dem Informationsbereich sehen wir die Liste aller abrechenbaren Posten, die Teil der Rechnung sind. Jeder dieser Positionen stellt eine Rechnungsposition dar. Die Rechnungspositionen werden jedes Mal erstellt, wenn eine Aktivität oder ein Ereignis stattfindet, das dem Kunden in Rechnung gestellt werden soll. Die Preise für diese Rechnungspositionen werden in die entsprechende Preiskonfiguration aufgenommen.

Wenn eine neue Rechnung generiert wird, werden alle Rechnungspositionen, die Teil der neuen Rechnung sein sollen, gesammelt und in diese Rechnung eingefügt. Jede Rechnungsposition zeigt an, für welche Art von Ereignis es erstellt wurde, seinen Namen, seine Menge, die verwendete Preiskonfiguration, den Preis für jeden Artikel, den Zahlungsstatus und auch, ob es mit einer Rechnung verbunden ist oder nicht. Wenn eine Rechnung als bezahlt markiert wird, werden alle Rechnungspositionen, die Teil der Rechnung sind, ebenfalls als bezahlt markiert.

Nachfolgend finden Sie die Liste aller Rechnungspositionen für einen bestimmten Kunden. Wir können schnell sehen, welche Rechnungspositionen mit einer Rechnung verknüpft wurden und welche noch nicht erfasst wurden. Basierend auf diesen Informationen können wir problemlos neue Rechnungen erstellen, die die Rechnungspositionen für einen bestimmten Zeitraum abdecken.

<p align="center">
Debitorenrechnungspositionen (Listenbild)
<br>
<img width="2000" 
src="
https://github.com/spotilike/wiki/assets/76701186/54c9376d-3d66-42b2-83d8-fd1abf92b482
">
<br>
<a href="
https://manager.spotilike.com/web/customers/4G3bMAPRKydBnrokh0rz5q6Zlv20jJ79/invoice_items
">
https://manager.spotilike.com/web/customers/4G3bMAPRKydBnrokh0rz5q6Zlv20jJ79/invoice_items
</a>
</p>

# Exportiertes PDF: Was ist eine normale Rechnung?

Wie bereits erwähnt, kann eine Rechnung als PDF exportiert werden, das an die Kunden gesendet werden kann. Eine Rechnung wird an den Manager eines Kunden gerichtet. Es enthält die Informationen, die sich auf das Intervall beziehen, für das es generiert wird. Es enthält auch eine Tabelle, in der die Beträge aufgeführt sind, die nach Kategorien unterteilt sind, die vom Kunden angefordert werden. Der Gesamtbetrag errechnet sich nach Hinzurechnung der Steuer nach dem aktuell laufenden Prozentsatz nach den deutschen Vorschriften.

<p align="center">
Normale Rechnung (PDF-Beispiel)
<br>
<img width="750" 
src="
https://github.com/spotilike/wiki/assets/76701186/bfcd5878-4d21-48bd-b25e-9beae58ea2d5
">
<br>
<a href="
https://manager.spotilike.com/web/customers/4G3bMAPRKydBnrokh0rz5q6Zlv20jJ79/invoices/9jym2JlOMEWQ6Nm4tnGLePr5p4wXnR1A/export_invoice.pdf
">
https://manager.spotilike.com/web/customers/4G3bMAPRKydBnrokh0rz5q6Zlv20jJ79/invoices/9jym2JlOMEWQ6Nm4tnGLePr5p4wXnR1A/export_invoice.pdf
</a>
</p>

# Exportiertes PDF: Was ist eine Einzelrechnung?

Eine einzelne Rechnung ähnelt einer normalen Rechnung auf Rechnungspositionen. Der Hauptunterschied besteht darin, dass es sich um eine Rechnung handelt, die auf den manuellen Eingaben basiert durch die Administratoren. Es gibt nur eine Zeile in der Tabelle, die alle Informationen enthält, die die Administratoren in das Formular eingeben. Dieser Rechnungstyp enthält keine Rechnungspositionen.

<p align="center">

<br>
<img width="750" 
src="
https://github.com/spotilike/wiki/assets/76701186/35d323b9-5f2a-40bd-a884-027a8a878151
">
<br>
<a href="
https://manager.spotilike.com/web/customers/1/invoices/Pnkw0JR347ZEWxv8tKNMBgaLvOpV8bKj/export_invoice.pdf
">
https://manager.spotilike.com/web/customers/1/invoices/Pnkw0JR347ZEWxv8tKNMBgaLvOpV8bKj/export_invoice.pdf
</a>
</p>

# Wie erstelle ich eine neue Rechnung?

Das Formular zum Erstellen einer neuen Rechnung ist sehr einfach und unkompliziert. 

Die generierte Rechnung hat einen Rechnungscode im Format 
![Screenshot 2023-05-31 at 12 01 59 PM](https://github.com/spotilike/wiki/assets/76701186/ef43827b-c3f4-414c-98e9-b67b7efee1cf)

![Screenshot 2023-05-31 at 12 02 59 PM](https://github.com/spotilike/wiki/assets/76701186/5fbf1997-5d99-4d88-a7c4-4212338fde00)
 Dies ist die Abkürzung für Rechnung.

![Screenshot 2023-05-31 at 12 03 40 PM](https://github.com/spotilike/wiki/assets/76701186/5b0d9c07-16fb-4c80-b0c6-8fd30a0ab5c3) Dies ist eine vierstellige Zahl, die das Geschäftsjahr angibt.

![Screenshot 2023-05-31 at 12 04 16 PM](https://github.com/spotilike/wiki/assets/76701186/b23b5c45-80e0-406b-9a38-2336a6cf8bea) Dies ist eine zweistellige Zahl, die den Abrechnungsmonat angibt.

![Screenshot 2023-05-31 at 12 04 40 PM](https://github.com/spotilike/wiki/assets/76701186/5f327c50-81c3-4fa2-9a5f-1f30ef3d6052) Dies ist eine dreistellige Zahl, die die Rechnungsnummer angibt.

Eine Rechnung kann nur erstellt werden, wenn die resultierende Rechnung Code ist noch nicht vorhanden.

Sie selektieren den Kunden, für den Sie die Rechnung erstellen, wählen das Jahr und den Monat aus, das Feld Rechnungsnummer wird automatisch mit der nächstmöglichen Rechnungsnummer gefüllt, kann aber auch bearbeitet werden. Wenn Sie auf Fertig klicken. Es wird eine neue Rechnung generiert, die alle Rechnungspositionen für das ausgewählte Jahr und den ausgewählten Monat sammelt, die noch von keiner anderen Rechnung beansprucht wurden. Der Betrag wird automatisch berechnet.

<p align="center">
Normale Rechnung (Formularbildschirm)
<br>
<img width="1000" 
src="
https://github.com/spotilike/wiki/assets/76701186/1b54533f-2e0a-41a4-85e9-289e12b1c3bf
">
<br>
<a href="
https://manager.spotilike.com/web/generate_invoice/requirements
">
https://manager.spotilike.com/web/generate_invoice/requirements
</a>
</p>

Wenn Sie eine Rechnung erstellen möchten, die nicht von der Rechnungsposition abhängig ist, können Sie eine Individuelle Rechnung erstellen. Dies kann nützlich sein, wenn Sie eine Rechnung oder eine rückdatierte Rechnung manuell erstellen möchten. Die ersten Felder sind die gleichen wie bei der normalen Rechnung. BEs gibt auch zusätzliche Felder, in denen Sie den Kopf, Details, Menge, Preis für einen einzelnen Artikel und den Gesamtbetrag eingeben können. Diese Informationen werden in der Tabelle im Rechnungs-PDF in einer einzigen Zeile angezeigt. Wir haben bereits ein Beispiel für eine einzelne Rechnung gesehen.

<p align="center">
Individuelle Rechnung (Formularbild)
<br>
<img width="1000" 
src="
https://github.com/spotilike/wiki/assets/76701186/d67c411b-2488-427a-baeb-2b246aa6dd39
">
<br>
<a href="
https://manager.spotilike.com/web/generate_invoice/requirements
">
https://manager.spotilike.com/web/generate_invoice/requirements
</a>
</p>

# Was sind offene Rechnungen?

Administratoren können den Überblick über die Rechnungen behalten, die noch nicht über die Offene verrechnet wurden Schaltfläche Rechnungen auf dem Kundenbildschirm. Hier werden alle Rechnungen aller Kunden angezeigt, die noch nicht bezahlt wurden. 

<p align="center">
Alle Kunden > offene Rechnungen
<br>
<img width="750" 
src="
https://github.com/spotilike/wiki/assets/76701186/af7a1a3e-df26-4ce8-b0a3-f017842d400e
">
<br>
<a href="
https://manager.spotilike.com/web/customers
">
https://manager.spotilike.com/web/customers
</a>
</p>

<p align="center">
Rechnungen öffnen (Listenbild)
<br>
<img width="2000" 
src="
https://github.com/spotilike/wiki/assets/76701186/35e1116a-5254-43c1-89a9-9acf0c0c3670
">
<br>
<a href="
https://manager.spotilike.com/web/customers/open_invoices
">
https://manager.spotilike.com/web/customers/open_invoices
</a>
</p>

# Wo kann ich auf die Kundenrechnungen und Rechnungspositionen zugreifen?

Da die Verfolgung der Zahlungen und zugehörigen Posten für einen Kunden von größter Bedeutung ist, wurde der Zugriff auf die Rechnungspositionen und Rechnungen in der oberen Leiste des Kundenshow-Bildschirms gewährt. Wir können auch die pric zeigenE-Konfiguration, die für die Berechnung von Rechnungspositionen für diesen Kunden verwendet wird. Dies macht es einfach, wenn Sie zwischen Kunden navigieren und die rechnungsbezogenen Informationen für diesen bestimmten Kunden sehen möchten. Wir haben bereits die Rechnungspositionen und Rechnungen gesehen.

<p align="center">
Kunde (Bildschirm anzeigen)
<br>
<img width="1000" 
src="
https://github.com/spotilike/wiki/assets/76701186/545a08c8-cc86-48f3-9e3c-3c94948820a2
">
<br>
<a href="
https://manager.spotilike.com/web/customers/4G3bMAPRKydBnrokh0rz5q6Zlv20jJ79
">
https://manager.spotilike.com/web/customers/4G3bMAPRKydBnrokh0rz5q6Zlv20jJ79
</a>
</p>



