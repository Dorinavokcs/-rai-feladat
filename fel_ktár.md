# 3 Backend programozás – Könyvtári kölcsönzések API

Az alábbi feladatban egy **könyvtári kölcsönzéseket** kezelő webalkalmazás backend szerverét kell elkészítenie.

## 1. Projekt létrehozása

Hozzon létre backend szerver projektet az Ön által választott programnyelven és fejlesztési környezetben! A projektmappát **„Vezetéknév_Keresztnév_backend”** formában nevezze el! A feladat megoldása során ékezetmentes azonosítókat és állományneveket is használhat.

## 2. Adatbázis

Készítsen adatbázist **konyvtar** néven!

## 3. Adatmodell és táblák

A lenti leírás alapján:

**a.** Hozzon létre ORM modelleket a megfelelő adattípusokkal és beállításokkal!
**b.** A **konyvtar** adatbázisban hozza létre a két táblát!

### Táblák

#### `kategoria` tábla

| mező | típus      | megkötés                         |
| ---- | ---------- | -------------------------------- |
| id   | egész szám | elsődleges kulcs, auto increment |
| nev  | szöveg     | kötelező, egyedi                 |

#### `kolcsonzes` tábla

| mező             | típus      | megkötés                                |
| ---------------- | ---------- | --------------------------------------- |
| id               | egész szám | elsődleges kulcs, auto increment        |
| kategoriaId      | egész szám | idegen kulcs → `kategoria.id`, kötelező |
| konyvCim         | szöveg     | kötelező, min. 2 karakter               |
| kolcsonzoNev     | szöveg     | kötelező, min. 3 karakter               |
| kolcsonzesDatuma | dátum      | alapértelmezett: aktuális dátum         |
| hataridoNap      | egész szám | kötelező, 1–60 között                   |
| visszahozva      | logikai    | kötelező (true/false)                   |

> Megjegyzés: a modellben az idegen kulcs kapcsolatot úgy alakítsa ki, hogy lekérdezéskor a kategória neve is könnyen visszaadható legyen.

## 4. Alapértelmezett dátum

Oldja meg, hogy ha a **kölcsönzés dátuma** nem kerül megadásra, akkor annak **alapértelmezett értéke az aktuális dátum** legyen! (ORM szinten javasolt.)

## 5. Kezdő adatok (seed)

Töltse fel a **kategoria** táblát az alábbi rekordokkal:

| id | nev              |
| -: | ---------------- |
|  1 | Regény           |
|  2 | Sci-fi           |
|  3 | Ismeretterjesztő |
|  4 | Gyermek          |
|  5 | Történelem       |
|  6 | Informatika      |

---

## Végpontok

A további feladatok megoldása során ügyeljen arra, hogy a megoldása az elvárt végpontokon kívül **egyéb végpontokat ne tartalmazzon**, és a kontrollerekben ne legyen felesleges kód. (A PDF-ben is ez az elvárás. )

### 6. Összes kölcsönzés lekérdezése

Hozzon létre végpontot az adatbázisban szereplő **összes kölcsönzés** lekérdezésére az alábbi beállításokkal! Oldja meg, hogy a válaszban a **kategoria nev** mezője is szerepeljen!

**Metódus:** GET
**URL:** `/api/kolcsonzes`
**Body:** üres
**Válasz:** JSON

Lehetséges válasz (200 OK):

```json
[
  {
    "id": 1,
    "kategoria": "Informatika",
    "konyvCim": "TypeScript alapok",
    "kolcsonzoNev": "Teszt Elek",
    "kolcsonzesDatuma": "2026-02-22",
    "hataridoNap": 14,
    "visszahozva": false
  }
]
```

Vagy (elfogadható alternatíva), ha a kategória objektumként jelenik meg:

```json
[
  {
    "id": 1,
    "kategoria": { "id": 6, "nev": "Informatika" },
    "konyvCim": "TypeScript alapok",
    "kolcsonzoNev": "Teszt Elek",
    "kolcsonzesDatuma": "2026-02-22",
    "hataridoNap": 14,
    "visszahozva": false
  }
]
```

### 7. Új kölcsönzés rögzítése

Hozzon létre végpontot **új kölcsönzés rögzítésére** az alábbi beállításokkal!

**Metódus:** POST
**URL:** `/api/kolcsonzes`
**Body:** JSON
**Válasz:** JSON/szöveges

**Elvárások:**

* Sikeres rögzítés esetén: **201 CREATED** és az új rekord azonosítóját tartalmazó JSON.
* Bármely kötelező mező hiányakor vagy validációs hibánál: **400 BAD REQUEST** és `"Hianyos adatok."` üzenet.

Példa kérés:

```json
{
  "kategoriaId": 6,
  "konyvCim": "NestJS alapok",
  "kolcsonzoNev": "Kiss Anna",
  "kolcsonzesDatuma": "2026-02-22",
  "hataridoNap": 21,
  "visszahozva": false
}
```

(Elfogadható az is, ha a kliens küld egy `_id` vagy `id` mezőt, de a szervernek ezt figyelmen kívül kell tudnia hagyni.)

Sikeres válasz (201 CREATED):

```json
{ "id": 7 }
```

### 8. Kölcsönzés törlése

Hozzon létre végpontot a kölcsönzés törlésére az alábbi beállításokkal!

**Metódus:** DELETE
**URL:** `/api/kolcsonzes/{id}`
**Body:** üres

**Elvárások:**

* Sikeres törlés: **204 NO CONTENT**
* Ha az azonosító nem létezik: **404 NOT FOUND** és `"A kolcsonzes nem letezik."`

---

## 9. Backend teszt kollekció

Hozzon létre **Thunder Client vagy Postman** kollekciót **Backend teszt** néven, amelyben az összes útvonalat ellenőrzi! Exportálja a kollekciót a projekt gyökér könyvtárába **Backend_teszt** néven! (A PDF mintájára. )

## 10. Leadás (csomagolás)

A projektmappát tömörítés előtt tisztítsa meg a felesleges állományoktól (pl. `node_modules`, build mappák), de a feladatmegoldást tartalmazó fájlokat ne törölje!
A forráskódot tömörítse be **Vezetéknév_Keresztnév_backend.zip** néven!
A tömörített állomány tartalmazza az adatbázist létrehozó SQL scriptet / migrációt / seed leírást is (ORM-től függően).

