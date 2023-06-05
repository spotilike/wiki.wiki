# Dateien

Ein Datei-Element, auch File Item genannt, dient zum Hochladen von Bilddateien, die als Spot-Logos für die Spots Ihrer Wahl verwendet werden können. Diese Dateien werden als Kategorie Bilder hochgeladen. Beim Erstellen oder Bearbeiten eines Spots werden diese Bilddateien als Vorlagen aus der Kategorie angezeigt, zu der der Spot gehört. 

Ein Dateielement muss einen Titel und einen Bildanhang haben, es muss auch angeben, ob es als aktiv markiert ist oder nicht. Die Größe der angehängten Datei muss kleiner als 0,2 Megabyte sein und die zulässigen Dateitypen sind "image/jpeg" und "image/png". 

Managerportal verwendet das Gem namens "Paperclip" für das Hochladen der Anhänge. Die Konfigurationen  für die Büroklammer geben den Speicherort an, an dem die eigentlichen Dateien gespeichert werden, wenn ihre Referenz in den Datenbankeintrag eingefügt wird. Der Manager verwendet Amazon S3 als Speichermechanismus für diese Dateien.

Der Hauptzweck der Dateielemente besteht darin, Bilder hochzuladen, die als Vorlagen behandelt werden. Diese Vorlagenbilder können beim Erstellen oder Bearbeiten eines Spots als Volltonbilder festgelegt werden.

_Weitere Informationen finden Sie in der config.paperclip_defaults im Code._

## Wie erstelle ich ein Dateielement?

Um ein neues File Item anzulegen, wählen Sie 'Dateien' aus den Navigationspunkten des managerportals aus und klicken Sie in der oberen Leiste auf die Schaltfläche 'Neues Datei-Element anlegen'. Es sollte ein Formular geöffnet werden, das wie das folgende Formular aussieht.

<p align="center">
Allgemein – Neuen Datei-Element anlegen (Formularbildschirm)
<br>
<img width="1000" 
src="
https://github.com/spotilike/wiki/assets/76701186/201756a9-73b2-40f6-8f7e-00231a788ddb
">
<br>
<a href="
https://manager.spotilike.com/web/file_items/new 
">
https://manager.spotilike.com/web/file_items/new 
</a>
</p>

Das Formular zum Erstellen eines neuen Dateielements besteht aus zwei Teilen. Im allgemeinen Teil müssen wir die erforderlichen Informationen bereitstellen, zu denen der Name, die Beschreibung, der Aktive und die Kategorie gehören. Als Beispiel wurde im Screenshot die Kategorie "*WM* Entertainment" ausgewählt. Diese Kategorie wird für die Spots erstellt, die Entertainment-Spots auf den Weihnachtsmärkten sind. 

Im zweiten Teil des Formulars müssen wir das eigentliche Bild angeben, das als Vorlage hochgeladen werden muss. Die Anforderungen an die Bildgröße und den Dateityp wurden bereits erwähnt. Wie auch im folgenden Screenshot zu sehen ist, muss die Datei entweder ein PNG oder ein JPG sein und die Auflösung muss 225x225 Pixel betragen. Die tatsächliche Dateigröße kann bis zu 0,2 Megabyte betragen. Es wird empfohlen, eine Datei hochzuladen, die nicht größer als 50 Kilobyte ist.

<p align="center">
File Upload – Neuen Datei-Element anlegen (Formularbildschirm)
<br>
<img width="1000" 
src="
https://github.com/spotilike/wiki/assets/76701186/710f3f53-2898-49fb-a376-3b51374c0d64
">
<br>
<a href="
https://manager.spotilike.com/web/file_items/new 
">
https://manager.spotilike.com/web/file_items/new 
</a>
</p>

Das Formular zum Erstellen eines neuen Dateielements besteht aus zwei Teilen. Im allgemeinen Teil müssen wir die erforderlichen Informationen bereitstellen, zu denen der Name, die Beschreibung, der Aktive und die Kategorie gehören. Als Beispiel wurde im Screenshot die Kategorie "*WM* Entertainment" ausgewählt. Diese Kategorie wird für die Spots erstellt, die Entertainment-Spots auf den Weihnachtsmärkten sind. 

Im zweiten Teil des Formulars müssen wir das eigentliche Bild angeben, das als Vorlage hochgeladen werden muss. Die Anforderungen an die Bildgröße und den Dateityp wurden bereits erwähnt. Wie auch im folgenden Screenshot zu sehen ist, muss die Datei entweder ein PNG oder ein JPG sein und die Auflösung muss 225x225 Pixel betragen. Die tatsächliche Dateigröße kann bis zu 0,2 Megabyte betragen. Es wird empfohlen, eine Datei hochzuladen, die nicht größer als 50 Kilobyte ist.

<p align="center">
Kategorien (Listenbildschirm)
<br>
<img width="1000" 
src="
https://github.com/spotilike/wiki/assets/76701186/78e1f9fb-869b-4063-970e-fd3c49d59cc8
">
<br>
<a href="
https://manager.spotilike.com/web/file_items/new 
">
https://manager.spotilike.com/web/file_items/new 
</a>
</p>

Wenn wir einen neuen Spot erstellen oder einen vorhandenen Spot bearbeiten, der zu dieser Kategorie gehört, können wir das Vorlagenbild als Spotbild verwenden. Als Spot-Bild muss zum Zeitpunkt der Erstellung eines neuen Spots zur Verfügung gestellt werden. Es würde uns das Leben erleichtern, wenn wir einen neuen Spot erstellen, da wir zu diesem Zeitpunkt eine Vorlage verwenden können. Das Spotbild können wir dann später ändern, wenn uns die entsprechenden Grafiken zur Verfügung stehen. 

Wir können den folgenden Screenshot sehen, in dem wir im Spot-Bearbeitungsformular im Schritt für das Spot-Logo die Option sehen können, das Vorlagenlogo zu verwenden, das wir zuvor erstellt haben.

<p align="center">
Spot Editieren (Formularbildschirm)
<br>
<img width="1000" 
src="
https://github.com/spotilike/wiki/assets/76701186/4aa17b36-d951-4b6b-865f-1a2e08ce98a2
">
<br>
<a href="
https://manager.spotilike.com/web/spots/GkqXwBANPQlLedO7f7DdZ3gz8DmJ0vxR/edit
">
https://manager.spotilike.com/web/spots/GkqXwBANPQlLedO7f7DdZ3gz8DmJ0vxR/edit
</a>
</p>
