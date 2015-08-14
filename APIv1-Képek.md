#Képek kezelése

##Képek hozzáadása hirdetéshez
Új képeket ad hozzá egy létező hirdetéshez. _(A hirdetést egy másik API hívással létre kell hozni)_

    POST /api/v1/hirdetesek/{hirdetesId}/kepek
    Content-Type: multipart/form-data

A válaszban visszakapjuk a feltöltött képek adatait.

**Paraméterek:**

* hirdetesId: a hirdetés azonosítója, amihez a képeket csatolni szeretnénk

##Példa kérés

    POST /api/vi/hirdetesek/878732432kjhsdf78/kepek HTTP/1.1
    HOST www.aprohirdetes.com
    Auth-Key: XXX
    Content-Type: multipart/form-data; boundary=---bkuehdkadhaksdhkasj

##Példa válasz

    {
      "status": "true",
      "errors":
      [
      ],
      "data":
      {
        "fileMeret": "858223",
        "fileNev0": "eredetinev.jpg",
        "filenev1": "aaaaaaa_bbbbbbbbb.jpg",
        "filenev2": "aaaaaaa_bbbbbbbbb.thumbnail.jpg",
        "sorszam": "1"
      }
    }     
