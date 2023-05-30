# Push News

Push-News ermöglichen es Kunden, mit den Nutzern ihrer Bonuskarten zu kommunizieren. Die Kommunikation erfolgt über Push-Benachrichtigungen, die vom Managerportal an die Benutzer der spotilike mobilen Anwendung gesendet werden. Managerportal verwendet das "Houston" -Rails-Juwel zum Senden von Apple-Push-Benachrichtigungen an iPhone-Benutzer und das "fcm" -Schienen-Juwel zum Senden von Firebase Cloud Messaging-Push-Benachrichtigungen an Android-Benutzer. Im folgenden Screenshot sehen Sie die Liste der Vorlagen zum Senden von Push-Benachrichtigungen an die Benutzer. Die Push-Benachrichtigung kann entweder keinen Anhang enthalten und führt dazu, dass die spotilike-Anwendung nur gestartet wird, wenn die Benutzer darauf klicken. Oder sie können ein li enthaltennk zu einer Website oder einem Deal. Da Push-Nachrichten eine Funktion sind, mit der Kunden ihre Benutzer erreichen können. Die Push-News-Vorlagen berücksichtigen jeweils nur die Benutzer eines bestimmten Kunden. Es bedeutet, dass es nicht erlaubt ist, eine Push-Nachricht zu erstellen, die an alle Benutzer aller Kunden geht.

Die Push-News (Listenbildschirm) sind sehr einfach. Sie können eine neue Vorlage mit der Schaltfläche "Neue Vorlage erstellen" in der oberen Leiste erstellen und können auch die Liste aller vorherigen Vorlagen im Hauptinhalt des Bildschirms sehen. Die Push-News-Funktion wurde früher Push-Benachrichtigungen genannt, so dass Sie diesen Namen in einigen Teilen des Projekts finden können, z. B. endet der Link (oder die Route) der Seite auch mit dem alten Namen.

<p align="center">
Push-News (Listenbildschirm)
<br>
<img width="2000" 
src="
https://github.com/spotilike/wiki/assets/76701186/fba964f2-cdfd-452a-bcae-a798b42da9f8
">
<br>
<a href="
https://manager.spotilike.com/web/push_notifications
">
https://manager.spotilike.com/web/push_notifications
</a>
</p>

# Eine Push-News im Detail:

Eine Push-News-Vorlage wurde unten gezeigt. Jede neue Push-Vorlage wird anhand eines bestimmten Kriteriums erstellt. Diese Kriterien helfen uns zu entscheiden, welche Benutzer wir mit den Push-Nachrichten benachrichtigen. Das einfachste Kriterium ist es, alle Benutzer eines Kunden zu benachrichtigen.

Im folgenden Beispiel können Sie im Informationsbereich sehen, dass in der linken oberen Ecke "Push an all User" (Push an all users) steht. Das bedeutet, dass diese Vorlage verwendet wird, um alle Benutzer des Kunden zu benachrichtigen, die die Bonuskartenfunktion verwenden.

Im Titelnamen ist der Teil "Wolfgang Klee:" ein Präfix, das den Namen des Kunden enthält. TDer eigentliche Titel der Vorlage lautete "Nicht vergessen". Weitere Bereiche, die sich auf den Informationsteil beziehen, werden im nächsten Abschnitt behandelt.

Am Ende der Vorlage befindet sich ein Button "Push an 7 User". Die Zahl 7 gibt an, dass es insgesamt 7 Benutzer gab, die dem angegebenen Kriterium entsprachen. Wenn Sie auf diese Schaltfläche klicken, wird eine Push-Nachricht an alle diese Benutzer gesendet. Push-Nachrichten werden auf Seiten der Nutzer in Form von Push-Benachrichtigungen empfangen. Klickt der Nutzer auf die Push-News-Benachrichtigung, dann wird je nach Konditionen entweder nur die spotilike App geöffnet, oder der Deal wird geöffnet, oder die angehängte Website wird geöffnet.

<p align="center">
Push-News (Bildschirm anzeigen)
<br>
<img width="2000" 
src="
https://github.com/spotilike/wiki/assets/76701186/e3e0fe9e-65c1-438a-bb8a-21fa8a149ca9
">
<br>
<a href="
https://manager.spotilike.com/web/push_notifications/5Gez21mOKdbYjvB3T1gVpnl3JkaLXB0E
">
https://manager.spotilike.com/web/push_notifications/5Gez21mOKdbYjvB3T1gVpnl3JkaLXB0E
</a>
</p>

# Wie erstelle/bearbeite ich Push News?

Wie wir wissen, sind die Push-Nachrichten die Benachrichtigungen, die die spotilike Kunden an ihre Bonuskartenbenutzer senden können. Sie tun dies, indem sie eine Vorlage erstellen und dann die Nachrichten an die Benutzer senden, die die Kriterien der Vorlage erfüllen. In diesem Abschnitt werden wir uns das Formular zum Erstellen der Push-News-Vorlagen ansehen.

Ein Benutzer ist jemand, der die spotilike mobile Anwendung verwendet und die Bonuskarte des aktuellen Kunden erworben hat. Der aktuelle Kunde ist der Besitzer oder Vertreter der Bonuskarte. Der Erwerb der Bonuskarte bedeutet, dass die Bonuskarte für den Benutzer initialisiert wurde.

Im Managerportal-Code ist eine Entität mit dem Namen Rabatt-Benutzerkarte vorhanden. Eine Instanz der Rabattbenutzerkarte wird für einen Benutzer erstellt, wenn der Benutzer anfängt, ein Bonus-Karte (früher bekannt als Rabattkarte). Die Unterscheidung zwischen Rabattkarte und Rabatt-Benutzerkarte ist wichtig. Der Kunde erstellt eine Rabattkarte. Und die Benutzer besitzen die Rabatt-Benutzerkarten. Beispielsweise erstellt ein Kunde eine Rabattkarte in managerportal und diese wird in der mobilen App angezeigt. Wenn fünf Benutzer anfangen, Stempel für diese Rabattkarte zu sammeln, gibt es in der Datenbank fünf Instanzen von Rabattbenutzerkarten.

Im ersten Teil des Formulars muss die Zielgruppe ausgewählt werden. Dafür gibt es vier Möglichkeiten. Die erste ist "Push an all Kunden" (Push an alle Benutzer). Diese Option wählt alle Benutzer aus, die die Rabattbenutzerkarten für eine der Rabattkarten des Kunden erworben haben. Es gibt kein weiteres Kriterium für diese Option.

Alle anderen Optionen bestehen aus einigen zusätzlichen Kriterien. Die zweite Option ist "Push an all die seit [X] Monaten nicht mer gestempelt haben". Für diese Option müssen Sie auch die Anzahl der Monate eingeben. Zusätzlich können Sie auch eine bestimmte Bonuskarte auswählen. Diese Vorlage führt dazu, dass Benutzer, die für die Anzahl der angegebenen Monate keine Briefmarken gesammelt haben, weitergeleitet werden.

Die dritte Option ist "Push an all Mit mindestens [X] Stempeln". Für diese Option müssen Sie die Mindestanzahl von Briefmarken. Ebenso können Sie auch eine bestimmte Bonuskarte auswählen. Diese Art von Vorlage führt dazu, dass die Benutzer, die mindestens die angegebene Anzahl von Briefmarken gesammelt haben, weitergeleitet werden.

Die letzte Option ist "Push an all, dene noch maximal [X] Stempel fehlen". Ähnlich wie bei der vorherigen Option müssen Sie auch einen numerischen Wert für die Anzahl der Briefmarken angeben und Sie können bei Bedarf auch eine bestimmte Bonuskarte auswählen. Diese Art von Vorlage führt dazu, dass die Benutzer, denen ein Maximum der bereitgestellten Anzahl von Stempeln fehlt, weitergeleitet werden.

<p align="center">
Zielgruppe auswählen - Erstellen / Bearbeiten einer Push-Nachricht (Formularbildschirm)
<br>
<img width="2000" 
src="
https://github.com/spotilike/wiki/assets/76701186/acc491c0-c850-4dde-9b3a-c7f2fb1d44ad
">
<br>
<a href="
https://manager.spotilike.com/web/push_notifications/new
">
https://manager.spotilike.com/web/push_notifications/new
</a>
</p>

Im zweiten Teil des Formulars geben wir den eigentlichen Inhalt der Push-News-Vorlage und nicht das Kriterium an. Die Inhalte bestehen aus einem Namen, einem Text und einem Call to Action. Der Name und der Text werden als Titel bzw. Nachricht der Benachrichtigung verwendet. Die dritte Option, also Call-to-Action, wird für einen Anhang zu den Push-News verwendet. Es kann entweder eine Website oder ein Deal sein. Im Falle einer Website können Sie eine Web-URL in das Textfeld eingeben. Wenn die Push-Nachrichten an die Benutzer gesendet werden und sie auf die Benachrichtigung klicken, wird die bereitgestellte Web-URL in der spotilike-Anwendung geöffnet. Wenn nun die Deal-Option als Aufruf an actio ausgewählt wird,n wird die Liste der entsprechenden Angebote in der Dropdown-Liste ausgefüllt. Sie können einen Deal aus der Liste auswählen, um ihn mit den Push-News anzuhängen.

In der gesamten Form gab es zwei ähnliche Dropdowns, in denen die Kunden Bonuskarten bzw. Angebote auswählen konnten. Bei der Betrachtung des Codes haben wir den Mangel an Funktionalität festgestellt, die den Fall für die Auswahl "Alle Bonuskarten" und "Alle Angebote" behandelt. Es verbindet derzeit nicht alle Bonuskarten und alle Angebote mit den Push-Nachrichten. Derzeit gibt es keine Möglichkeit, mehrere Deals auszuwählen. Die Funktionalität funktioniert jedoch für die Fälle, in denen eine einzelne Bonuskarte oder ein individueller Deal ausgewählt wird.

<p align="center">
Allgemein - Erstellen / Bearbeiten einer Push-Nachricht (Formularbildschirm)
<br>
<img width="2000" 
src="
https://github.com/spotilike/wiki/assets/76701186/c4faa3db-f2a6-4492-a1f1-6208becf5ed0
">
<br>
<a href="
https://manager.spotilike.com/web/push_notifications/new
">
https://manager.spotilike.com/web/push_notifications/new
</a>
</p>