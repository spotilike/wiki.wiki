# Notizen

Notizen ist eine Funktion, die nur für die Administratoren erstellt wurde, der Hauptzweck der Notizen besteht darin, die Aktivitäten zu verfolgen, die die Administratoren ausführen müssen. Darüber hinaus können wir nachvollziehen, welche Aktivitäten durchgeführt wurden und wer sie durchgeführt hat.

Jeder Kunde, der dem managerportal hinzugefügt wird, wird von einem Administrator hinzugefügt. Wenn die Anzahl der Administratoren im Managerportal steigt, benötigen wir eine Art System, um zu protokollieren, welcher Kunde von welchem Administrator betreut wird. Darüber hinaus kann es einen Kunden geben, der noch kein Kunde von spotilike geworden ist, aber ein potenzieller Kunde ist. Wir brauchen ein System, um diese Kunden im Auge zu behalten.

Das Manager Portal löst die zuvor genannten Probleme, indem es den Administratoren ermöglicht, neue potenzielle Kunden zu erstellen. In den Kundendetails können wir auch einen Administrator als Handler für diesen bestimmten Kunden zuweisen.

Lassen Sie uns nun sehen, wo die Noten ihre Rolle spielen. Diese Notizen werden von den Administratoren erstellt. Sie bestehen aus einem Namen, Details, Startdatum und Enddatum. Ein Administrator ist ein Manager des Managerportals mit den Zugriffsrechten von spotilike reader und höher.  Wenn eine neue Notiz gespeichert wird, hängen wir auch den Kunden des Managers an die neue Notiz an. Wenn diese Notiz später von einem anderen Manager geändert wird, hängen wir auch ihren Namen an die Liste der Benutzer an, die mit dieser Notiz interagiert haben.

<p align="center">

<br>
<img width="2000" 
src="
https://github.com/spotilike/wiki/assets/76701186/7fa51e8b-9ca2-47ec-b353-3f526e3d2e63
">
<br>
<a href="
https://manager.spotilike.com/web/notes
">
https://manager.spotilike.com/web/notes
</a>
</p>

Die Notizen, die an einen spotilike Kunden angehängt sind, werden auch auf dem Kundenshow-Bildschirm angezeigt. Dies kann uns helfen, den Überblick über alle Aktivitäten zu behalten, die die Administratoren im System in Bezug auf einen bestimmten Kunden dokumentiert haben. Angenommen, ein Administrator trifft sich mit einem neuen Kunden, der ein neuer spotilike-Kunde werden möchte. Der Administrator erstellt einen neuen potenziellen Kunden für sie im Managerportal und fügt sich selbst als Handler hinzu. Darüber hinaus werden sie selbst als Manager dieses Kunden zugewiesen. Jetzt werden alle Notizen, die sie erstellen, für den neuen Kunden erstellt. Der Vorteil ist, dass, wenn der Manager die gesamte Korrespondenz mit dem Kunden in den Notizen dokumentiert, wir diese wichtigen Informationen für jeden Kunden an der richtigen Stelle in der ManagerPortal, das wir in Zukunft lesen und darauf verweisen können.

<p align="center">
Kundenhinweise als <br>
<img width=“500" 
src="
https://github.com/spotilike/wiki/assets/76701186/5fa59e88-0cee-4659-a426-e2a39c628e2a
">
</p>

Alle Manager, die die Rechte von spotilike reader oder höher haben, können die Liste aller Notizen auf dem Notizlistenbildschirm anzeigen. Wenn ein Manager auf die Notizen des aktuellen Kunden zugreifen möchte, mit dem sein Konto verknüpft ist, kann er es in der Navigation finden, wie in dem Screenshot, auf dem "Wolfgang Klee Notizen" uns zur Liste aller Notizen führt, die mit dem Kunden "Wolfgang Klee" verbunden sind.  Wir können auch die Liste der Kundennotizen auf dem Kundenshow-Bildschirm anzeigen (wie auf der nächsten Seite gezeigt).

<p align="center">
Bevorstehende Notizen
<br>
<img width="2000" 
src="
https://github.com/spotilike/wiki/assets/76701186/18c5a8e6-44ee-4ae1-997b-3904c125b6e7
">
<br>
<a href="
https://manager.spotilike.com/web/notes/upcoming
">
https://manager.spotilike.com/web/notes/upcoming
</a>
</p>

Die "Kommenden Notizen" führen uns zur Liste der Noten, die aktuell gültig und noch nicht abgelaufen sind. Diese Entscheidung wird auf der Grundlage des Start- und Enddatums getroffen. Dies kann hilfreich sein, wenn Sie die anstehenden Notizen schnell herausfiltern möchten. 
Der Kundenanzeigebildschirm zeigt den Handler des Kunden im Informationsbereich. Darüber hinaus sind die Namen von allen Managern, die mit den Notizen dieses Kunden interagiert haben, wie sie auch im Informationsabschnitt unter dem Handler eingetragen sind. 

<p align="center">
Customer (show screen)
<br>
<img width="2000" 
src="
https://github.com/spotilike/wiki/assets/76701186/16a0af5d-4f67-4359-97ce-1744238b1fa3
">
<br>
<a href="
https://manager.spotilike.com/web/customers/m6jw71zNopxlPWX8hvqWGE4a5Leg82qn
">
https://manager.spotilike.com/web/customers/m6jw71zNopxlPWX8hvqWGE4a5Leg82qn
</a>
</p>

## Eine Anmerkung im Detail:

Auf dem Bildschirm zur Anzeige von Notizen können wir alle Details einer Notiz anzeigen. Es gibt auch eine Bearbeitungsschaltfläche in der oberen Leiste, mit der wir die Notiz ändern können.

Der Name und die Detailfelder der Notiz sind einfach. Sie enthalten den Inhalt der eigentlichen Notiz. Die Startdatumszeit und die Enddatumszeit können zugewiesen werden, so dass wir verfolgen können, bis wann die Notiz gültig ist. Diese Informationen werden auch verwendet, um die bevorstehenden Notizen anzuzeigen, wie wir bereits gesehen haben. Die nächsten beiden Felder sagen uns, wann die Notiz zum ersten Mal erstellt wurde und wann sie zuletzt bearbeitet wurde. Der Ersteller ist der Name des Managers, der die Notiz zum ersten Mal erstellt hat. Benutzern is tDie Liste enthält die Namen aller Manager, die die Notiz geändert haben. Die Kundenliste ist ebenfalls eine ähnliche Liste wie die Benutzerliste. Es zeigt uns die Namen aller Kunden, denen die mit dieser Notiz verbundenen Manager zugeordnet sind. Wenn Sie überprüfen möchten, welcher Kunde an welchen Kunden gebunden ist, können wir dies in der Liste aller Manager überprüfen. Die Liste aller Manager kann über den Punkt "Benutzer" in der Navigation aufgerufen werden. Wenn Sie die Details Ihres eigenen Kontos überprüfen möchten, können Sie diese im Profilbildschirm überprüfen. Der Name des Kunden, mit dem Ihr Konto verknüpft ist, wird ebenfalls im Profilbildschirm erwähnt. 

<p align="center">
Hinweis (Bildschirm anzeigen)
<br>
<img width="2000" 
src="
https://github.com/spotilike/wiki/assets/76701186/a7138425-798f-4d45-ae95-7b156f3e05cd
">
<br>
<a href="
https://manager.spotilike.com/web/notes/7GX2JbEnRWyq1PayfBPelOkKDvmZNx50
">
https://manager.spotilike.com/web/notes/7GX2JbEnRWyq1PayfBPelOkKDvmZNx50
</a>
</p>

## Wie erstelle/bearbeite ich eine Notiz?

Das Formular zum Erstellen einer Notiz ist sehr einfach. Der Titel und die Detailfelder sind Pflichtfelder. Die Felder start datetime und end datetime sind optional. Der Name Ihres Benutzerkontos und der Name des KundenMER, mit dem Ihr Benutzerkonto verbunden ist, wird aus Ihrem Managerprofil entnommen und beim Speichern an eine Notiz angehängt.

Wenn Sie eine Notiz bearbeiten, die von einer anderen Person erstellt wurde, wird Ihr Name der Notiz als Benutzer dieser Notiz hinzugefügt. 

<p align="center">
Notiz anlegen / bearbeiten (Formularbild)
<br>
<img width="2000" 
src="
https://github.com/spotilike/wiki/assets/76701186/73edafab-f190-4f0d-a7d7-a0e2170cfef4
">
<br>
<a href="
https://manager.spotilike.com/web/notes/new
">
https://manager.spotilike.com/web/notes/new
</a>
</p>

