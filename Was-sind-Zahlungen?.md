# Zahlungen

Die Funktion spotilike Zahlungen ermöglicht es den Nutzern der spotilike mobilen Anwendungen, Zahlungen an die Spots zu tätigen. Es gibt eine Reihe von Anforderungen, die erfüllt sein müssen, bevor die Zahlungen geleistet werden können. Die Zahlungsmethode für die Zahlung ist giropay. Giropay war früher als paydirekt bekannt, daher werden diese Namen austauschbar verwendet. Giropay bietet einen Dienst namens oneKlick an, mit dem Nutzer spotilike t autorisieren können.o giropay Zahlungen im Auftrag der Nutzer vornehmen. Die Benutzer müssen nur einmal autorisieren, anstatt für jede einzelne Zahlung zu autorisieren. 

Im Managerportal sehen die Kunden im Bildschirm Zahlungen die Zahlungsvorgänge der letzten 30 Tage. Um Zahlungen für ihre Spots akzeptieren zu können, müssen sich die spotilike Kunden zunächst mit giropay autorisieren lassen. 

Die letzten fünf Zahlungsvorgänge sind auch auf dem spotilike managerportal Dashboard einsehbar. 

<p align="center">
Zahlungsverkehr (letzte 30 Tage)
<br>
<img width="2000" 
src="
https://github.com/spotilike/wiki/assets/76701186/4df2d8ba-6e80-4968-ac24-424c0576155f
">
<br>
<a href="
https://test.spotilike.com/web/payments
">
https://test.spotilike.com/web/payments
</a>
</p>

<p align="center">
Paydirekt (letzte 5 Zahlungsvorgänge) - Managerportal Dashboard
<br>
<img width="2000" 
src="
https://github.com/spotilike/wiki/assets/76701186/e4e6a632-25f2-42c8-a499-b8eec3925837
">
<br>
<a href="
https://test.spotilike.com/
">
https://test.spotilike.com/
</a>
</p>

# Wie bezahle ich in den Geschäften mit der spotilike App?

Das spotilike Managerportal integriert giropay als Zahlungsmethode. Die Nutzer der spotilike App können Zahlungen an die Spots vornehmen. Diese Spots müssen paydirekt als Zahlungsmethode aktivieren. Giropay stellt den Händlern (Shopbetreibern) auf Anfrage eine Merchant Authorization Reference (MAR) zur Verfügung. Dieser MAR-Schlüssel kann verwendet werden, um die Zahlungen für den Shop des Händlers zu identifizieren und zu authentifizieren. Die fleckige cuStomer können MAR anfordern und den Managerportal-Administratoren zur Verfügung stellen. Mit Eingabe des MAR-Wertes im Spot und Aktivierung von paydirekt (bisheriger Name von giropay) wird die Option zur Zahlung an diesen Spot aktiviert. Die Endnutzer der spotilike App können dann Zahlungen vor Ort tätigen. 

Wir haben bereits gesehen, wie die Zahlungen im Managerportal aussehen. Wir betrachten nun den Bezahlvorgang aus der Perspektive des Endverbrauchers.

<p align="center">
Zahlungen - Spot-Erstellung / Bearbeitung (Formularbildschirm)
<br>
<img width="750" 
src="
https://github.com/spotilike/wiki/assets/76701186/57e53554-6a28-4fe3-b7f4-e4bfe8f6aff1
">
<br>
<a href="
https://test.spotilike.com/web/spots/5/edit
">
https://test.spotilike.com/web/spots/5/edit
</a>
</p>

## 1. spotilike mit Giropay verbinden (paydirekt)
Giropay hieß früher paydirekt, deshalb steht auf den Screenshots paydirekt statt Giropay. Bevor Sie spotilike mit Giropay verbinden, müssen Sie sicherstellen, dass Sie die Giropay-App auf Ihrem Gerät installiert haben und mit Ihrem Giropay-Konto angemeldet sind. 

Wenn Sie im Infobildschirm der spotilike App auf die Schaltfläche "Mit Paydirekt verbinden" klicken, sehen Sie einen unteren Blattdialog, in dem die Schaltfläche "Mit Paydirekt verbinden" angezeigt wird. mit paydirekt" sowie Schaltflächen zur Verbindung des "paydirekt-Kontos" bzw. "Weitere Informationen".  

Wenn Sie auf den paydirekt-Konto-Button klicken, werden Sie zum Autorisierungsprozess des Giropay weitergeleitet. Im Rahmen dieses Autorisierungsprozesses erteilen Sie spotilike die Erlaubnis, Zahlungen in Ihrem Namen mit der Zahlungsart oneKlick von Giropay zu tätigen. OneKlick sorgt dafür, dass Sie nur einmal autorisieren müssen und Zahlungen im Nachhinein problemlos vornehmen können.

<p align="center">
<img width="300" 
src="
https://github.com/spotilike/wiki/assets/76701186/85f7babd-7cac-480c-b0df-3b21474341a7
">
<br>
App > Info
</p>

<p align="center">
<img width="300" 
src="
https://github.com/spotilike/wiki/assets/76701186/30b5de6a-0bff-463b-9223-2a8aad60bb06
">
<br>
App > Info > Mit Paydirekt verbinden
</p>

Nachdem Sie spotilike erfolgreich mit giropay autorisiert haben, können Sie zurück zur spotilike App gehen. Sie werden feststellen, dass die spotilike App jetzt zwei Schaltflächen oben auf dem Infobildschirm anzeigt. Dies sind "Verbunden mit Paydirekt" bzw. "Alle Paydirekt-Zahlungen".

An dieser Stelle haben Sie spotilike erfolgreich mit giropay verbunden. Sie werden jetzt able Zahlungen an alle Stellen zu leisten, die Zahlungen über Giropay akzeptieren.

Eine Sache, die hier zu erwähnen ist, ist, dass Sie in der spotilike App angemeldet sein sollten, bevor Sie sich mit giropay verbinden. Sie loggen sich in der spotilike App über den Bonuskarten-Bildschirm ein. Es gibt mehrere Methoden zum Einloggen (Google, Facebook, Apple, E-Mail). Beim Einloggen erhalten Sie einen Affiliate-Code, der auf dem Bonuskarten-Bildschirm sichtbar ist. 

<p align="center">
<img width=“300" 
src="
https://github.com/spotilike/wiki/assets/76701186/6315174e-4f96-496c-b713-3d6c2a57c352
">
<br>
Giropay-Autorisierung erfolgreich > spotilike App 
</p>

<p align="center">
<img width=“300" 
src="
https://github.com/spotilike/wiki/assets/76701186/f8d8c604-4ba1-4e10-9a26-dd6e56923d04
">
<br>
App > Info
</p>

Wenn Sie nach erfolgreicher Verbindung bereits Zahlungen über spotilike getätigt haben, sehen Sie diese im Dialog "Alle Paydirekt-Zahllungen". Wenn Sie zum ersten Mal eine Verbindung herstellen, ist diese Liste leer.

Jede Zahlungsposition im list zeigt das Logo des Spots, den Gesamtbetrag in Euro, den Namen des Spots, den Status der Kasse und die Notiz, die Sie zusammen mit dem Zahlungsbetrag eingeben. Es zeigt auch das Datum und die Uhrzeit der Erstellung des Checkouts für jede Zahlung an.

<p align="center">
<img width=“300" 
src="
https://github.com/spotilike/wiki/assets/76701186/f53c2be1-ea34-4815-9279-fd333865ea8a
">
<br>
App > Info > Alle Paydirekt-Zahlungen
</p>

## 2. Bezahlen Sie mit der spotilike App
Sobald die Autorisierung abgeschlossen ist. Sie können an Spots bezahlen, die Zahlungen unterstützen. Unten haben wir Screenshots für eine Zahlung an einen Spot-Padershop mit Sitz in Paderborn. Wir navigieren zuerst zum Spot-View-Bildschirm. Wir können es entweder im Spot-Tab finden oder wir können es in der Kartenansicht finden auf der Registerkarte Karte. Da dieser Spot Zahlungen über giropay (paydirekt) oneKlick unterstützt, sehen Sie den "Bezahlen"-Button neben dem Bonuskarten-Button. Wenn Sie auf diese Schaltfläche klicken, sehen Sie den Zahlungsbildschirm. Es nimmt den Betrag in Euro und eine Notiz, die Sie an der Kasse anhängen können. Nachdem Sie das Formular ausgefüllt haben, können Sie auf "jetzt bezahlen" klicken.

<p align="center">
<img width=“300" 
src="
https://github.com/spotilike/wiki/assets/76701186/6286383a-6372-4b5e-9ab9-3b999c3b9add
">
<br>
App > Spots > Paderborn
</p>

<p align="center">
<img width=“300" 
src="
https://github.com/spotilike/wiki/assets/76701186/c0835e03-5ef3-428c-8e85-e51890f3bbd6
">
<br>
App > Spots > Paderborn > jetzt bezahlen
</p>

Wenn Sie auf die Schaltfläche "jetzt bezahlen" klicken, können Sie im Dialogfeld eine Vorschau der Zahlung anzeigen. Wenn dir alles gut aussieht. Sie können mit der Zahlung fortfahren, indem Sie auf den Button "Fortfahren" klicken. Wenn Sie die Zahlung nicht fortsetzen und/oder Änderungen vornehmen möchten, können Sie die Option "Abbrechen" (Abbrechen) Schaltfläche.

Wenn nach Abschluss der Zahlung alles reibungslos gelaufen ist, erhalten Sie eine Benachrichtigung von spotilike (und auch von giropay). Sie können die Zahlung in der Liste aller Zahlungen auf dem Infobildschirm überprüfen. Es sollte nun die letzte Zahlung oben in der Liste angezeigt werden. 

<p align="center">
<img width=“300" 
src="
https://github.com/spotilike/wiki/assets/76701186/0bdf3c00-a9aa-4707-963a-00d54199e155
">
<br>
App > Spots > Paderborn > jetzt bezahlen
</p>

<p align="center">
<img width=“300" 
src="
https://github.com/spotilike/wiki/assets/76701186/ba3d586c-7939-4df0-b8f8-a62a1c8f36b8
">
<br>
App > Info > Alle Paydirekt-Zahlungen
</p>

## 3. Spotilike von Giropay trennen (paydirekt)
Wenn Sie die spotilike App vom giropay trennen möchten, damit keine neuen Zahlungen mit giropay oneKlick getätigt werden können, können Sie dies tun, indem Sie im Info-Bildschirm auf den Button "Verbunden mit Paydirekt" klicken. Bevor Sie die gekoppelte Verbindung entfernen, werden Sie über die Ergebnisse dieser Aktivität gewarnt und um Ihre Zustimmung gebeten. Wenn Ihre spotilike-Autorisierung erfolgreich von giropay entwertet wurde, erhalten Sie eine Benachrichtigung. Wenn Sie sich erneut mit demselben Konto verbinden, werden Sie muss eine neue Giropay-Autorisierung erstellen. Wenn Ihr spotilike-Konto mit der vorherigen Autorisierung übereinstimmt, sehen Sie auch Ihre vorherigen Zahlungen in der Liste. Wenn Sie die spotilike-Autorisierung vollständig trennen möchten, sollten Sie zuerst die Verbindung zur App trennen, dann in Ihrem Giropay-Konto nachsehen, um alle dort vorhandenen Berechtigungen zu entfernen, außerdem entfernen Sie die Daten Ihrer zuvor getätigten Zahlungen, Sie müssen spotilike für die Datenentfernung anfordern. Eine Möglichkeit, dies zu tun, ist durch Spotilike Konto löschen Prozess.

<p align="center">
<img width=“300" 
src="
https://github.com/spotilike/wiki/assets/76701186/1eda436f-99de-42fe-97f0-0403776b2edf
">
<br>
Spotilike von Giropay trennen
</p>


