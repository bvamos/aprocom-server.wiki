#Hirdetések kezelése

##Hirdetés feladása
Egy új hirdetést hoz létre a megadott adatokkal.
_(A hirdetéshez kapcsolódó képeket másik API hívás segítségével lehet feltölteni.)_

    POST /api/v1/hirdetesek

A válaszban visszakapjuk az új hirdetés egyedi azonosítóját.

###Payload
- tipus (string) A hirdetés típusa. Lehetséges értékek: keres, kinal. Alapértelmezett: kinal.
- **cim** (string) A hirdetés rövid címe. 
- **szoveg** (string) A hirdetés szövege. Maximális hossz: 3000 karakter.
- egyebInfo (string) Egyéb infó mező. Pl. egy link külső weboldalra, YouTube link, stb.
- ar (int) A meghirdetett ár. Alapértelmezett: 0
- **kategoria** (string) Hirdetés kategóriájának neve. A lehetséges értékek az oldal alján a Kategóriák fejezetben találhatók.
- **helyseg** (string) Hirdetés helységének neve. A lehetséges értékek az oldal alján a Helységek fejezetben találhatók.
- **hirdeto** (object) A hirdető adatai.

A hirdeto objektum mezői:
- id (string) A regisztrált hirdető azonosítója. Ha létezik, betöltjük az adatait, majd felülírjuk a további mezők értékeivel.
- email (string) A hirdetésben megjelenő email cím. Nem kötelező, de ha meg van adva, nem lehet üres.
- nev (string) A hirdető neve.
- iranyitoszam (string) A hirdetésben megjelenő irányítószám.
- telepules (string) A hirdetésben megjelenő település.
- cim (string) A hirdetésben megjelenő cím.
- orszag (string) A hirdetésben megjelenő ország.

###Példa kérés
    {
      "cim": "Teszt hirdetés",
      "szoveg": "Ez a hirdetés szövege.",
      "ar": 4990,
      "kategoria": "lakas",
      "helyseg": "paks",
      "hirdeto": 
      {
        "id": "sdf8787ysdfsdf98",
        "email": "valami@akarmi.hun"
      }
    }

###Példa válasz
    {
      "status": "true",
      "errors":
      [
      ],
      "data":
      {
        "id": "123ngf3122312k3jh228",
        "cim": "Teszt hirdetés",
        "szoveg": "Ez a hirdetés szövege.",
        "ar": 4990,
        "kategoria": "lakas",
        "helyseg": "paks",
        "hirdeto": 
        {
          "id": "sdf8787ysdfsdf98",
          "email": "valami@akarmi.hun"
        }
      }     
    }

#Kategóriák listája


#Helységek listája
