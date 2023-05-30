# Deal

Ein Deal ist ein Angebot, das von den Spotbesitzern für die Endnutzer erstellt wird. Es ist mit einem Spot verbunden. Ähnlich wie bei Spots werden auch Angebote in den mobilen Anwendungen angezeigt. Sie können für die Spotbesitzer sehr hilfreich sein, um die Menschen in ihrer Gegend zu ihrem Platz zu ziehen. Die Listenansicht für die Angebote ist ganz einfach. Es listet alle Deals und eine Schaltfläche in der oberen Leiste ein, um einen neuen Deal zu erstellen. Beachten Sie, dass der folgende Screenshot als Administratorbenutzer erstellt wurde. Die Version von managerportal, die den Kunden angezeigt wird, finden Sie im späteren Teil dieses Dokuments. 

Im nächsten Teil werden wir uns die Details eines bestimmten Geschäfts ansehen.  

<p align="center">
Angebote (Listenbildschirm)
<br>
<img width="2000" 
src="
https://github.com/spotilike/wiki/assets/76701186/290986d2-3fa9-4eee-a719-bed7544cbd91
">
<br>
<a href="
https://manager.spotilike.com/web/deals
">
https://manager.spotilike.com/web/deals
</a>
</p>

# Eine Detailansicht des Deals:

In der Detailansicht eines Deals können wir den Titel, die Schaltfläche "Bearbeiten" und die Schaltfläche "Löschen" in der oberen Leiste verwenden. 

Der Informationsteil enthält den Text. Dieser Text wird in den mobilen Anwendungen angezeigt, wenn das Deal-Bild aus irgendeinem Grund nicht geladen wurde. Es wird auch als Platzhalter verwendet. Wenn das Laden des Bildes länger dauert, ist dieser Text für die Benutzer sofort sichtbar und nicht ein leerer Bildschirm. Der Informationsbereich zeigt auch die Website des Spots. Am Ende zeigt es die Stelle, zu der diese Deal ist verbunden.

Die Views-Abschnitte zeigen, wie oft dieser Deal heute in den spotilike mobilen Anwendungen besucht wurde. Spotilike verfügt über ein Aktivitätsprotokollierungssystem, das nützlich ist, um die Aktivitäten des Benutzers der mobilen Anwendung im Managerportal zu protokollieren. Weitere Details zu den Aktivitäten werden in der API-bezogenen Dokumentation des Managerportals erläutert. 

Der letzte Abschnitt heißt Image, es zeigt das Deal-Bild, das die Endbenutzer in den spotilike mobilen Anwendungen sehen. 

<p align="center">
Deal (Bildschirm anzeigen)
<br>
<img width="2000" 
src="
https://github.com/spotilike/wiki/assets/76701186/ee834c61-0161-4691-8d41-ebfaa733f63c
">
<br>
<a href="
https://manager.spotilike.com/web/deals/OrpZLdQJ0Gx37yExH3l8BmARje5DPkNn
">
https://manager.spotilike.com/web/deals/OrpZLdQJ0Gx37yExH3l8BmARje5DPkNn
</a>
</p>

# Wie erstelle / bearbeite ich einen neuen Deal?

Das Formular für die Erstellung eines Geschäfts ist ziemlich einfach. Im allgemeinen Abschnitt geben wir den Namen, den Text und den Haftungsausschluss für den Deal an. Alle diese drei Felder sind Textfelder. Disclaimer-Feld ist ein Textbereich, was normalerweise ein größeres Textfeld ist. Dies ist nützlich, wenn der Haftungsausschlusstext groß ist. Am Ende des ersten Abschnitts des Formulars befindet sich eine aktiv-Checkbox, mit der der Status eines Deals zwischen aktiv und inaktiv umgeschaltet werden kann. 

<p align="center">
Allgemein - Neuen Deal anlegen / bearbeiten (Formularbildschirm)
<br>
<img width="2000" 
src="
https://github.com/spotilike/wiki/assets/76701186/456fba75-d475-4116-8b8d-ec981fd88e44
">
<br>
<a href="
https://manager.spotilike.com/web/deals/new
">
https://manager.spotilike.com/web/deals/new
</a>
</p>

Im zweiten Teil des Formulars werden weitere Details zu einem Deal abgefragt. Das Website-Feld ist ein Textfeld. Spots kann über dieses Website-Feld externe Links zu ihren Websites oder den Seiten der spezifischen Angebote bereitstellen. Wenn ein Geschäft in der mobilen Anwendung besucht wird, wird dieser Link für die Schaltfläche der Deal-Website verwendet. Das Spot-Feld ist ein Dropdown-Feld, es wird verwendet, um den neuen Deal mit einem bestimmten Spot zu verbinden. Dies ist erforderlich, um sicherzustellen, dass der Deal abgeschlossen werden kann.wn unter den Deals dieses Ortes. Es kann bei Bedarf auch geändert werden. Der letzte Teil ist das Bild für den Deal, das in der App angezeigt wird. Die Abmessungen der Bilder, die für Deals hochgeladen werden, betragen 1600 x 2960 Pixel. Die Größe des Bildes muss länger als 0,4 MB sein. Die unterstützten Dateitypen sind jpeg, gif und png. Für die Handhabung von Anhängen wurde das Edelstein "Büroklammer" verwendet. Paperclip ist eine einfache Dateianhangsbibliothek. Die Details der Büroklammer finden Sie unter https://github.com/thoughtbot/paperclip.

<p align="center">
Details - Erstellen / Bearbeiten eines neuen Deals (Formularbildschirm)
<br>
<img width="2000" 
src="
https://github.com/spotilike/wiki/assets/76701186/0d95d2c6-604f-4250-bf05-af7a9b2a6e8e
">
<br>
<a href="
https://manager.spotilike.com/web/deals/new
">
https://manager.spotilike.com/web/deals/new
</a>
</p>