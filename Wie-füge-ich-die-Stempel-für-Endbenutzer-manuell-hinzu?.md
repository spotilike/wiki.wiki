# Manuell Stempeln

Es kann eine Situation geben, in der ein Spotbesitzer einem Benutzer Stempel zuweisen muss. Der Grund kann ein technisches Problem oder etwas anderes sein. Um die Stempel manuell zuzuweisen, verfügt das spotilike Managerportal über einen eigenen Bildschirm namens "Manuell Stempeln", der unten gezeigt wurde.

Dieser Bildschirm ist für die Administratoren nicht direkt zugänglich, da er eine bestimmte Aufgabe für einen bestimmten Kunden ausführt. Um einem Endbenutzer Stempel zuzuweisen, benötigen wir seinen spotilike Benutzercode, der auch als Affiliate-Code bezeichnet wird. Die Benutzer können diesen spotilike Benutzercode in der spotilike App finden. Sie ist im Reiter "Bonuskarten" unter dem Button "Empfehlen" verfügbar. Ein Beispiel ist im Screenshot aus der spotilike-Anwendung zu sehen.

Es kann vorkommen, dass ein Administrator manuelle Stempel für einen Endbenutzer für eine bestimmte Bonuskarte eines bestimmten Platzes erstellen muss, der zu einem bestimmten Kunden gehört. Da wir wissen, dass der Bildschirm "Manuell Stempeln" für die Administratoren nicht direkt zugänglich ist, benötigen wir ein Verwaltungskonto, das die Rolle des "Eigentümers - Alle Berechtigungen" für diesen Kunden hat. 
Um ein Administratorkonto auf die Rolle "Eigentümer - Alle Berechtigungen" herabzustufen, müssen wir zunächst sicherstellen, dass wir ein anderes Administratorkonto mit der Rolle "Superadmin - Alle Berechtigungen" haben. Wir benötigen ein Superadmin-Konto, um die Rolle des ersten Administrators von Besitzer zu Administrator wiederherzustellen, sobald die manuellen Stempel erfolgreich zugewiesen wurden. 

Wir werden ein Beispiel für das Szenario vorstellen, in dem ein Administrator manuelle Stempel für einen Endbenutzer erstellen muss.

Was brauchen wir? - Wir benötigen zwei Administratorkonten, die Informationen über die Bonuskarte und den Benutzercode des Benutzers.

Unsere beiden Administratorkonten für dieses Beispiel lauten wie folgt:

> business@spotilike.com, Rolle: Superadmin, Kunde: spotilike GmbH

> asif.altaf@spotilike.com, Rolle: Superadmin, Kunde: spotilike GmbH

Die Informationen über die Bonuskarte lauten wie folgt:

> Name der Bonuskarte: Franco Karte

> Kundenname: Pizzeria & Ristorante Franco

Die Informationen über den Endbenutzer lauten wie folgt:

> Benutzercode: SNPXW

Die Aufgabe besteht darin, dass der Administrator Asif Altaf einen Stempel für den Benutzer SNPXW für die Bonuskarte Franco Karte erstellen soll.

<p align="center">
Manuell Stempeln
<br>
<img width="1000" 
src="
https://github.com/spotilike/wiki/assets/76701186/ed429f55-80f7-4df9-a089-d633a31b9a6e
">
<br>
<a href="
https://manager.spotilike.com/web/discount_cards/stamps/new
">
https://manager.spotilike.com/web/discount_cards/stamps/new
</a>
</p>

<p align="center">
<img width="1000" 
src="
https://github.com/spotilike/wiki/assets/76701186/78bc2fb0-8c4c-4232-bea6-94655972f8f1
">
<br>
1. Login als Benutzer asif.altaf@spotilike.com
</p>

<p align="center">
Benutzercode (Affiliate-Code) 
<br>
<img width=“500" 
src="
https://github.com/spotilike/wiki/assets/76701186/3dd1006b-d2eb-481f-892e-84024325142f
">
<br>
spotilike App > Bonuskarten > Empfehlen
</p>

<p align="center">
<img width="1000" 
src="
https://github.com/spotilike/wiki/assets/76701186/2cbeeae1-fdab-4f8b-9187-3ad3aa09fdfa
">
<br>
2. Suchen Sie auf der Registerkarte Benutzer nach dem Manager asif.altaf und bearbeiten Sie ihn.
</p>

<p align="center">
<img width="1000" 
src="
https://github.com/spotilike/wiki/assets/76701186/909e4144-3825-4757-833a-03fb50a0b08d
">
<br>
3. Ändern Sie die Rolle in Eigentümer und den Kunden in die Pizzeria & Ristorante Franco
</p>

<p align="center">
<img width="1000" 
src="
https://github.com/spotilike/wiki/assets/76701186/b53d4742-57a0-403b-8635-e28005b94d60
">
<br>
4. Melden Sie sich erneut als asif.altaf an, Sie werden feststellen, dass dieser Manager jetzt ein EIGENTÜMER ist, wie es in der rechten oberen Ecke angegeben ist.
</p>

<p align="center">
<img width="1000" 
src="
https://github.com/spotilike/wiki/assets/76701186/e9319ccd-590b-4b38-9c6a-d2dd82270c9b
">
<br>
5. Wählen Sie den Tab Manuell Stempeln, füllen Sie das Formular aus und klicken Sie auf Fertig
</p>

<p align="center">
<img width="500" 
src="
https://github.com/spotilike/wiki/assets/76701186/73ed8c62-467c-4fb5-af76-3bb9a6c2fe34
">
<br>
6. Der neu erstellte Stempel sollte in der spotilike Anwendung des Benutzers unter der Registerkarte Bonuskarten sichtbar sein.
</p>

<p align="center">
<img width="1000" 
src="
https://github.com/spotilike/wiki/assets/76701186/e8e077f6-6779-4a9c-923c-98b990644363
">
<br>
7. Sie können die Protokolle auch mit dem Button Verlauf aus Schritt #5 überprüfen
</p>

<p align="center">
<img width="1000" 
src="
https://github.com/spotilike/wiki/assets/76701186/f24c5988-1b29-4ef2-9c1f-da151620af55
">
<br>
8. Melden Sie sich nun als business@spotilike.com im managerportal an und suchen Sie den Manager asif.altaf im Reiter Benutzer, um ihn zu bearbeiten
</p>

<p align="center">
<img width="1000" 
src="
https://github.com/spotilike/wiki/assets/76701186/38215b10-5e53-4288-82cb-bf927ecf598c
">
<br>
9. Machen Sie den Benutzer asif.altaf zu einem Superadmin des Kunden spotilike GmbH, wie es am Anfang war
</p>