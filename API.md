# AproAPI
Az Aprohirdetes.com REST API egy automatizalhato feluletet kinal az Aprohirdetes.com-on megjeleno hirdetesek kezelesehez:
* hirdetes feladasa, modositasa, torlese, hosszabitasa
* kepek kezelese

Ezen az oldalon megtalalhatod az API hasznalatahoz szukseges informaciokat.

##Keresek adatformatuma

Ahol azt kulon nem jeloljuk, ott a kereseknel adatformatum JSON. 
Ehhez az alabbi HTTP Header beallitasa szukseges:

     Accept: application/json
     
##Valasz

A valaszok szinten JSON formatumban erkeznek, amit a `Content-Type: application/json` fejlec jelez.
A szerver altal kuldott valaszok tomoritve vannak, erre utal a `Content-Encoding: gzip` HTTP Header.

###HTTP statuszok

Az API a standard HTTP status ertekekkel jelzi a keresek feldolgozasanak eredmenyet.
A hasznalt ertekek az alabbiak:

* Sikeres kerest jelento statuszok:
** 200: A szerver a kerest sikeresen feldolgozta. Hibauzenet erkezhet a valaszban, de az nem feldolgozasi hibat jelent.
** 204: A szerver a kerest sikeresen feldolgozta, de a valasz üres.
* Hibas kerest jelento statuszok:
** 400: Hibas keres. Pl. nincs küldött adat egy POST keresben.
** 401: Azonositasi hiba. Vagy nincs Auth-Key HTTP Header, vagy az erteke nem megfelelo, esetleg nincs jogosultsag a meghivott eroforrashoz.
** 500: Szerver oldali feldolgozasi hiba. Jelentsd nekem kerlek, es javitom!

###Sikeres valasz

Sikeres valasz eseten a JSON formatumu valasz igy nez ki:

    {
        "success": true,
        "errors":
        [
        ],
        "data":
        {
            "valami": "ertek",
            "szam": 456,
            "objektum":
            {
            		"mezo": "Mezo Erteke"
            	}
        }
    }
    
Mezok jelentese:

* success: true, ha az API hivas sikeres, ha valami hiba tortent, akkor false
* errors tömb: sikeres hivas eseten a figyelmezteteseket tartalmazza. Pl. tul hosszu egy mezo, ezert levagtuk a veget
* data objektum: az API hivas valaszanak adattartalma

###Sikertelen valasz

Sikertelen valasz eseten a JSON formatumu valasz igy nez ki:

    

    {
        "success": false,
        "errors":
        [
            {
                "hibaKod": 1028,
                "hibaUzenet": "A hirdetes objektum nem lehet ures"
            }
        ],
        "data":
        {
        }
    }

Mezok jelentese:

* success: true, ha az API hivas sikeres, ha valami hiba tortent, akkor false
* errors tömb: sikertelen hivas eseten a hibauzeneteket tartalmazza. Mezoi:
** hibaKod (int): hibauzenet azonositoja
** hibaUzenet (string): hibauzenet
* data objektum: az API hivas valaszanak adattartalma

##Azonositas

Az API hasznalatahoz a felhasznalonak minden keresnel azonositania kell magat.
Ehhez minden regisztralt felhasznalo generalhat maganak egy un. API Key-t a
https://www.aprohirdetes.com/felhasznalo/beallitasok oldalon.
Az azonositas egy erre a celra bevezetett HTTP Header mezo segitsegevel tortenik, 
aminek a neve _Auth-Key_.

Pelda authentikalt hivasra:

    GET /api/v1/hirdetesek HTTP/1.1
    Host: www.aprohirdetes.com
    Auth-Key: xxxxx

Ha az azonositas sikertelen, a valasz HTTP statusza 401.

<hr/>

##Hirdetes feladasa

    POST /api/v1/hirdetesek
