# Zusätzliche Aufgaben zum Projekt

## In diesem Abschnitt werden die zusätzlich gestellten Aufgaben dargestellt

### **Schnellzugriff**
- [Business Cases](#business-cases)
- [Klassendiagramme](#zwei-klassendiagramme)
- [Struktogramm](#struktogramm-login)
- [Sequenzdiagramm](#Sequenzdiagramm)
- [Programmablaufplan (PAP)](#pap)
- [Rekursion](#rekursion)
- [SQL Einbindung](#Zugriff-auf-SQL-Datenbank)
- [AWS S3 Bucket](#Speicher-für-Rezeptbilder)

### Business Cases
- **Case 1**: 

  Ein neuer Nutzer ist auf die App aufmerksam geworden und möchte sich neu registrieren. Dabei möchte er zunächst nur wenig persönliche Angaben machen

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

### Zugriff auf SQL Datenbank:

Zur Speicherung der Userdaten wird eine SQL Datenbank auf Supabase genutzt.

![SQLbefehle](https://github.com/FachinformatikerLabs/SmartFitAI/assets/144609374/25e637e1-e430-4bf9-a045-be4197b0c864)

![SQL-Datenbank](https://github.com/FachinformatikerLabs/SmartFitAI/assets/138661093/652502cf-07c0-4374-96ea-b0ae0ad961dc)

Überblick über die einzelnen Elemente der Datenbank:

![smartfit sql architecture](https://github.com/FachinformatikerLabs/SmartFitAI/assets/144609374/95d84d1f-fa4b-42e3-b796-e795e848ccb1)

Rezepte in der Datenbank

![recipestable](https://github.com/FachinformatikerLabs/SmartFitAI/assets/144609374/871c26f6-30a7-4b59-8602-e48c45471495)

### AWS S3 Bucket

Zum speichern von Rezeptbildern wurde ein AWS S3 Bucket eingerichtet in Supabase

![s3bucket](https://github.com/FachinformatikerLabs/SmartFitAI/assets/144609374/9d2da173-0483-4cd7-8ed4-9a07be111c99)
