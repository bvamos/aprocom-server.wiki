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

    `200 OK` - A szerver a kérést sikeresen feldolgozta. Hibaüzenet érkezhet a válaszban, de az nem feldolgozási hibát jelent.

    `204 No Content` - A szerver a kérést sikeresen feldolgozta, de a válasz üres.
-   **Hibás kérést jelentő státuszok:**

    `400 Bad Request` - Hibás kérés. Pl. nincs küldött adat egy POST kérésben.

    `401 Unauthorized` - Azonosítási hiba. Vagy nincs Auth-Key HTTP Header, vagy az értéke nem megfelelő.

    `403 Forbidden` - Nincs jogosultság a meghívott erőforráshoz.

    `500 Server Error` - Szerver oldali feldolgozási hiba. **Jelentsd nekem kérlek, és javítom!**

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

* success: true, ha az API hívás sikeres, ha valami hiba történt, akkor false
* errors tömb: sikeres hivás esetén a **figyelmeztetéseket** tartalmazza. Pl. túl hosszú egy mező, ezért levágtuk a végét
* data objektum: az API hívás válaszának adattartalma

###Sikertelen válasz

Sikertelen válasz esetén a JSON formátumú válasz így néz ki:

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

* success: true, ha az API hívás sikeres, ha valami hiba történt, akkor false
* errors tömb: sikertelen hívás esetén a hibaüzeneteket tartalmazza. Mezői:
  * hibaKod (int): hibaüzenet azonosítója
  * hibaUzenet (string): hibaüzenet
* data objektum: az API hívás válaszának adattartalma

##Azonosítás

Az API használatához a felhasználónak minden kérésnél azonosítania kell magát.
Ehhez minden regisztrált felhasználó generálhat magának egy ún. API Key-t a
https://www.aprohirdetes.com/felhasznalo/beallitasok oldalon.
Az azonosítás egy erre a célra bevezetett HTTP Header mező segítségével történik, 
aminek a neve _Auth-Key_.

Példa authentikált hívásra:

    GET /api/v1/hirdetesek HTTP/1.1
    Host: www.aprohirdetes.com
    Auth-Key: xxxxx

Ha az azonosítas sikertelen, a válasz HTTP státusza `401`.

