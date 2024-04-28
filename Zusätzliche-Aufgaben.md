# Zusätzliche Aufgaben zum Projekt

## In diesem Abschnitt werden die zusätzlich gestellten Aufgaben dargestellt

### **Schnellzugriff**
- [Business Cases](#business-cases)
- [Klassendiagramme](#zwei-klassendiagramme)
- [Struktogramm](#struktogramm-login)
- [Sequenzdiagramm](#Sequenzdiagramm)
- [Programmablaufplan (PAP)](#pap)
- [Rekursion](#rekursion)
- [Lambda und Map Funktion](#Lambda-Map)
- [Überladen] (#Überladen)
- [SQL Einbindung](#Zugriff-auf-SQL-Datenbank)
- [AWS S3 Bucket](#Speicher-für-Rezeptbilder)

### Business Cases
- **Case 1**: 

 Ein neuer Nutzer ist auf die App aufmerksam geworden und möchte sich neu registrieren. Dabei möchte
 er zunächst nur wenig persönliche Angaben machen

- **Case 2**:

  Bei einem Nutzer wurde eine Lebensmittelallergie auf Milchprodukte festgestellt. Er möchte dies in seinen Profildaten speichern, damit er nur Rezepte angezeigt bekommt, die keine Milchprodukte enthalten, bzw. Alternativen angegeben sind.

- **Case 3**:

  Ein Nutzer durchstöbert seinen Kühlschrank und findet dabei einige Zutaten. Er möchte sich daher Gerichte Anzeigen lassen, die die entsprechenden Zutaten enthalten.



### Zwei Klassendiagramme:
Klassendiagramme zu den Klassen Rezept, Benutzer und Nährwert


![Klassendiagramme SmartFitAI](https://github.com/FachinformatikerLabs/SmartFitAI/assets/138661093/933722f5-9d93-427f-a85d-5e63d3ead690)



### Struktogramm (Login):
![DarkFitAI](https://github.com/FachinformatikerLabs/SmartFitAI/assets/158026317/bfba164e-bab6-4709-8097-d9490fe79fdb)



### Sequenzdiagramm:


........


### PAP:
![PAP](https://github.com/FachinformatikerLabs/SmartFitAI/assets/138661093/6de8b854-435d-463d-9284-6cf5d729e06e)

### Rekursion:

Für die Rekursion haben wir uns überlegt beim Logout einen Countdown aufzurufen der ausgibt "App wird in x Sekunden geschlossen"

![rekursion](https://github.com/FachinformatikerLabs/SmartFitAI/assets/144609374/d0abf66f-dbef-4064-ae34-0cc53cbd43d7)

### Lambda Map
Vorbereitung für eine Erweiterung des Codes. Aktuell werden nur die Zutatenmengen für eine Portion angezeigt. Wird die Anzahl der Portionen erhöht, kann über die Map-Funktion berechnet werden, welche Zutaten benötigt werden, welche Nährwerte und Kalorien enthalten sind.
![Lambda Map](https://github.com/FachinformatikerLabs/SmartFitAI/assets/138661093/b50e45a4-808c-4366-b1df-6307982371e7)

### Überladen
Ein zufälliges Rezept wird ausgewählt und filtert alle Zutaten, die mindestes einen Vokal oder Umlaut enthalten, da dies alle sind, werden auch alle weiterhin angezeigt. Zurückgegeben wird eine Liste mit den überladenen Rezeptdetails, die identisch mit der Ausgangsliste sind.

![Overload](https://github.com/FachinformatikerLabs/SmartFitAI/assets/138661093/6d26e9c7-d760-4a5b-9adc-b52544b4a54a)
![Overload_2](https://github.com/FachinformatikerLabs/SmartFitAI/assets/138661093/f4551829-b504-4a90-9e7c-e30c1cc140c4)


### Zugriff auf SQL Datenbank:

Zur Speicherung der Userdaten wird eine SQL Datenbank auf Supabase genutzt.

![SQLbefehle](https://github.com/FachinformatikerLabs/SmartFitAI/assets/144609374/25e637e1-e430-4bf9-a045-be4197b0c864)

![SQL-Datenbank](https://github.com/FachinformatikerLabs/SmartFitAI/assets/138661093/652502cf-07c0-4374-96ea-b0ae0ad961dc)

Überblick über die einzelnen Elemente der Datenbank:


![smartfit sql architecture](https://github.com/FachinformatikerLabs/SmartFitAI/assets/144609374/0f997437-db17-4336-b9fd-2246a46c8a2f)

Rezepte in der Datenbank

![recipestable](https://github.com/FachinformatikerLabs/SmartFitAI/assets/144609374/871c26f6-30a7-4b59-8602-e48c45471495)

### AWS S3 Bucket

Zum speichern von Rezeptbildern wurde ein AWS S3 Bucket eingerichtet in Supabase

![s3bucket](https://github.com/FachinformatikerLabs/SmartFitAI/assets/144609374/9d2da173-0483-4cd7-8ed4-9a07be111c99)
