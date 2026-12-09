# 📚 Exchange-Books

***

## 👤 Projektinformationen

| **Autor** | thedawid999 |
| :--- | :--- |
| **Studiengang** | Angewandte Künstliche Intelligenz |
| **Projekt/Modul** | Projekt - Datenbanken |

***

## 🌟 Projektziel

Ziel dieses Projekts ist die Entwicklung der Datenbank für eine Buchtausch-App, über die Benutzer ihre Bücher an andere in der Nähe verleihen und selbst Bücher ausleihen können.

Im Mittelpunkt stehen:

- Ein normalisiertes relationales Datenmodell 
- Verwaltung von Büchern, konkreten Exemplaren, Anfragen und Ausleihen
- Übergabe per **Abholung** an einem Abholort oder per **Postversand**
- Räumliche Umkreissuche mit PostGIS
- Bewertungen, Wunschlisten und Nachrichten zwischen Benutzern
- Sicherung der Datenintegrität über Constraints, Index und Trigger

***

## ✨ Funktionalität

### 📖 Verleihen und Ausleihen

- Jeder Benutzer kann seine Bücher als **Exemplar** einstellen (Zustand, Ausleihdauer, Standard-Abholort)
- Ein anderer Benutzer stellt eine **Anfrage** (Status `offen`, `akzeptiert`, `abgelehnt`)
- Nach Zustimmung wird eine **Ausleihe** mit Beginn, vereinbartem und tatsächlichem Rückgabedatum angelegt
- Ein Exemplar kann nie gleichzeitig mehrfach aktiv verliehen sein

### 📦 Abholung und Postversand

- Exemplare werden über `postversand_moeglich` für den Versand freigegeben
- Anfrage und Ausleihe tragen eine `uebergabeart` (`abholung` oder `postversand`)
- Ein CHECK stellt sicher: Postversand hat keinen Abholort, Abholung hat immer einen
- Bei Postversand dient die Adresse des Entleihers als Lieferadresse

### 🗺️ Umkreissuche

Die Funktion `exemplare_im_umkreis(benutzer_id, radius_km)` liefert alle freien Exemplare anderer Benutzer innerhalb eines Radius (Standard 5 km), sortiert nach Entfernung. Sie arbeitet mit PostGIS (`geography`, `ST_DWithin`, `ST_Distance`, SRID 4326) und gibt alle Daten zurück, die für eine Kartenansicht nötig sind.

### 🔎 Status per View

| View | Zweck | Werte |
|:---|:---|:---|
| `V_Exemplar_Status` | Ist ein Exemplar verfügbar? | `frei`, `verliehen` |
| `V_Ausleihe_Status` | In welchem Zustand ist eine Ausleihe? | `aktiv`, `überfällig`, `beendet` |

Der Status wird nicht gespeichert, sondern aus den Daten abgeleitet. Dadurch kann er nie von den Daten abweichen.

### ⭐ Bewertungen

- Nach einer abgeschlossenen Ausleihe können Besitzer und Entleiher je eine Bewertung (1 bis 5 Sterne, optionaler Kommentar) abgeben
- Der Trigger `trg_pruefe_bewertung` ruft `pruefe_bewertung_berechtigung()` auf und lehnt Bewertungen für noch nicht abgeschlossene Ausleihen oder von nicht beteiligten Benutzern ab

### 💬 Wunschliste und Nachrichten

- **Wunschliste:** Bücher, die ein Benutzer gerne ausleihen möchte, abgleichbar mit freien Exemplaren
- **Nachrichten:** Chat zwischen zwei Benutzern, optional einer Anfrage zugeordnet

### 🔍 Weitere Abfragemöglichkeiten

Katalogsuche (Titel, ISBN, Genre, Sprache, Verlag, Autor), eigener Bereich je Benutzer, überfällige Ausleihen, Verleihhistorie je Exemplar und Auswertungen wie beliebteste Bücher.

***

## 🏗️ Datenmodell

<img width="1202" height="1076" alt="er modell" src="https://github.com/user-attachments/assets/07f5e648-9c22-4d7a-9f09-9ca8ed3669f4" />

### 🔗 Beziehungen über mehrere Tabellen

| Beziehung | Verbindungstabelle | Bedeutung |
|:---|:---|:---|
| Benutzer – Exemplar – Abholort | `Anfrage` | Ein Benutzer fragt ein Exemplar an einem gewünschten Abholort an |
| Benutzer – Exemplar – Abholort | `Ausleihe` | Wer erhält welches Exemplar an welchem vereinbarten Übergabeort |
| Benutzer – Buch | `Wunschliste` | Welche Bücher stehen auf der Wunschliste eines Benutzers |
| Buch – Autor | `Buch_Autor` | Welche Autoren haben welche Bücher geschrieben |

Bei Postversand ist `abholort_id` in `Anfrage` und `Ausleihe` NULL.

***

## 🗂️ Tabellen

| Tabelle | Inhalt |
|:---|:---|
| `Genre` | Literarische Kategorien |
| `Verlag` | Verlagsname und Sitz |
| `Sprache` | Sprache mit Sprachcode |
| `Buch` | Titel, ISBN, Erscheinungsjahr, Genre, Verlag, Sprache |
| `Autor` | Vor- und Nachname |
| `Buch_Autor` | Zuordnung Buch – Autor (n:m) |
| `Abholort` | Öffentliche Übergabeorte mit Adresse und Koordinaten |
| `Benutzer` | Kontaktdaten, Adresse, Koordinaten |
| `Exemplar` | Konkretes Buch eines Besitzers mit Zustand, Ausleihdauer, Standard-Abholort |
| `Wunschliste` | Wunschbücher eines Benutzers (n:m) |
| `Anfrage` | Ausleihwunsch mit Status und Übergabeart |
| `Ausleihe` | Verleihvorgang mit Beginn, Rückgabedatum und Übergabeart |
| `Bewertung` | Sterne und Kommentar zu einer Ausleihe |
| `Nachricht` | Chat zwischen Benutzern |

***

## 🛡️ Datenintegrität

| Regel | Umsetzung |
|:---|:---|
| Eindeutige Datensätze | Primärschlüssel in allen 14 Tabellen |
| Referenzielle Integrität | 20 Fremdschlüssel |
| Eindeutige Werte | UNIQUE auf E-Mail, ISBN und Sprachcode |
| Keine Doppelausleihe | Partieller Unique-Index `idx_nur_eine_aktive_ausleihe` auf `Ausleihe(exemplar_id) WHERE tatsaechliches_rueckgabedatum IS NULL` |
| Datumslogik | CHECK: Rückgabedatum liegt nach dem Ausleihbeginn |
| Wertebereiche | CHECK: Sterne 1 bis 5, Status, Übergabeart, Breitengrad ±90, Längengrad ±180 |
| Übergabelogik | CHECK: Postversand ⇔ kein Abholort |
| Bewertungsberechtigung | Trigger `trg_pruefe_bewertung` |

***

## 📊 Metadaten

| Kennzahl | Wert |
|:---|:---|
| Tabellen | 14 |
| Datensätze (Beispieldaten) | 140 (10 je Tabelle) |
| Attribute | 74 |
| Fremdschlüssel | 20 |
| CHECK-Constraints | 10 |
| UNIQUE-Constraints | 3 |
| Indizes | 18 (14 Primärschlüssel, 3 UNIQUE, 1 partiell) |
| Views | 2 |
| Funktionen | 2 (davon 1 Trigger-Funktion) |
| Trigger | 1 |
| Erweiterung | PostGIS |

***

## 🧪 Beispielabfragen

### Freie Bücher im Umkreis von 3 km um Benutzer 2 (Ben, München)

```sql
SELECT * FROM exemplare_im_umkreis(2, 3);
```

| Exemplar ID | Titel | Besitzer ID | ... | Entfernung |
|:---:|:---|:---|:---|---:|
| 5 | QualityLand | 5 | ... | 1,26 km |
| 1 | Faust I | 1 | ... | 2,82 km |
| 6 | Die unendliche Geschichte | 6 | ... | 2,99 km |

### Wunschbücher mit freiem, versandfähigem Exemplar

```sql
SELECT u.vorname, b.titel, e.exemplar_id
FROM Wunschliste w
JOIN Benutzer u ON u.benutzer_id = w.benutzer_id
JOIN Buch b ON b.buch_id = w.buch_id
JOIN Exemplar e ON e.buch_id = w.buch_id
     AND e.besitzer_id <> w.benutzer_id
     AND e.postversand_moeglich
JOIN V_Exemplar_Status es ON es.exemplar_id = e.exemplar_id
     AND es.status = 'frei';
```

| Wunsch von | Buch | Exemplar ID|
|:---|:---|:---:|
| Ben | Die Verwandlung | 2 |
| Leon | QualityLand | 5 |
| Greta | Tschick | 10 |
| Jonas | Tschick | 10 |

***

## ⚙️ Installation

Voraussetzung: PostgreSQL mit installierter PostGIS-Erweiterung.

Repository klonen

```bash
git clone https://github.com/thedawid999/Exchange-Books.git
cd Exchange-Books
```

Datenbank mit allen Tabellen und Beispieldaten anlegen

```bash
psql -U postgres -f 08_setup.sql
```

Verbindung zur Datenbank herstellen

```bash
psql -U postgres -d buchtausch
```

***

## 🔬 Verwendete Technologien

- PostgreSQL
- PostGIS
