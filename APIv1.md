# ApróAPI, verzió 1.0

Az Aprohirdetes.com REST API egy automatizálható felületet kínál az Aprohirdetes.com-on megjelenő tartalmak kezeléséhez.
Ezen az oldalon megtalálhatod az API használatához szükséges információkat.

##Erőforrások

* [[hirdetés kezelése|APIv1-Hirdetések]]: új hirdetés feladása, hirdetés módosítása, hirdetés törlése, hirdetés hosszabítása
* képek kezelése: képek hozzáadása hirdetéshez, kép törlése

##Kérések
Az erőforrásokat a `/api/` és az API verzió számával kell kezdeni. Példa egy valós kérésre:

    GET https://www.aprohirdets.com/api/v1/hirdetesek

Ahol azt külön nem jelöljük, ott a kéréseknél az adatformátum JSON, a karakter kódolás UTF8. 
Ehhez az alábbi HTTP Header beállítása szükséges minden kérésnél:

     Content-Type: application/json
     
##Válasz

A válaszok szintén JSON formátumban érkeznek, amit az `Accept: application/json` fejléccel kell kérni, és a válaszban a `Content-Type: application/json` fejléc jelez.
A szerver által küldött válaszok igény esetén tömörítve vannak, erre utal a `Content-Encoding: gzip` HTTP Header.

###HTTP státuszok

Az API a standard HTTP status értékekkel jelzi a kérések feldolgozásának eredményét.
A használt értékek az alábbiak:

-   **Sikeres kérést jelentő státuszok:**

    `200 OK` - A szerver a kerest sikeresen feldolgozta. Hibauzenet erkezhet a valaszban, de az nem feldolgozasi hibat jelent.

    `204 No Content` - A szerver a kerest sikeresen feldolgozta, de a valasz üres.
-   **Hibás kérést jelentő státuszok:**

    `400 Bad Request` - Hibas keres. Pl. nincs küldött adat egy POST keresben.

    `401 Unauthorized` - Azonositasi hiba. Vagy nincs Auth-Key HTTP Header, vagy az erteke nem megfelelo.

    `403 Forbidden` - Nincs jogosultsag a meghivott eroforrashoz.

    `500 Server Error` - Szerver oldali feldolgozasi hiba. **Jelentsd nekem kerlek, es javitom!**

###Sikeres válasz

Sikeres válasz esetén a JSON formátumú válasz így néz ki:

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
    
**Mezők jelentése:**

* success: true, ha az API hivas sikeres, ha valami hiba tortent, akkor false
* errors tömb: sikeres hivas eseten a figyelmezteteseket tartalmazza. Pl. tul hosszu egy mezo, ezert levagtuk a veget
* data objektum: az API hivas valaszanak adattartalma

###Sikertelen válasz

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

**Mezők jelentése:**

* success: true, ha az API hivas sikeres, ha valami hiba tortent, akkor false
* errors tömb: sikertelen hivas eseten a hibauzeneteket tartalmazza. Mezoi:
** hibaKod (int): hibauzenet azonositoja
** hibaUzenet (string): hibauzenet
* data objektum: az API hivas valaszanak adattartalma

##Azonosítás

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

