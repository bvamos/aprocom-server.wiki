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
Az alábbi lista tartalmazza a kategóriák kódjait, amiket az API hivásokban kell használni.

* Bazár: bazar
  * Vegyes: vegyes
  * Lakberendezés: lakberendezes
  * Ruha, kiegeszítő: ruha
  * Könyv, CD, DVD: konyv-cd-dvd
  * Építőanyag: epitoanyag
  * Műtárgy: mutargy
  * Ingyen elvihető: ingyen-elviheto
* Ingatlan: ingatlan
  * Lakás: lakas
  * Ház: haz
  * Építési telek: epitesi-telek
  * Albérlet: alberlet
  * Iroda, üzlethelyiség: iroda-uzlethelyiseg
  * Egyéb bérlemény: egyeb-berlemeny
  * Nyaraló: nyaralo
  * Garázs: garazs
  * Szántó, kiskert: szanto-kiskert
  * Szolgáltatás: ingatlan-szolgaltatas
* Jármű: jarmu
  * Személyautó: szemelyauto
  * Kishaszon: kishaszon
  * Haszonjármű: haszonjarmu
  * Pótkocsi, utánfutó: potkocsi-utanfuto
  * Motor: motor
  * Busz: busz
  * Lakókocsi: lakokocsi
  * Alkatrész: alkatresz
  * Gumi, felni: gumi-felni
  * Hajó: hajo
* Állás, munka: allas
  * Ipari: allas-ipari
  * Kereskedelmi: kereskedelmi
  * Szellemi: szellemi
  * Távmunka: tavmunka
  * Diákmunka: diakmunka
  * Egyéb: allas-egyeb
  * Tanítás: tanitas
  * Szolgáltatás: allas-szolgaltatas
  * Vállalkozás: vallalkozas
* Baba, mama: baba-mama
  * Babakocsi: babakocsi
  * Bababútor, kellék: bababutor
  * Babakocsi, hordozó: babakocsi-hordozo
  * Babaruha: babaruha
  * Kismama ruha: kismamaruha
  * Játék: gyerekjatek
  * Egyéb: baba-mama-egyeb
* Szabadidő: szabadido
  * Fényképezés: fenykepezes
  * Sportszer: sportszer
  * Hangszer: hangszer
  * Nyaralás: nyaralas
  * Életmód: eletmod
  * Kerékpár: kerekpar
* Számítástechnika: szamitastechnika
  * Alkatrész: alkatresz
  * Szoftver: szoftver
  * Hardver: hardver
  * Szolgáltatás: szamitastechnika-szolgaltatas
  * Internet: internet
  * Játékkonzol: jatekkonzol
* Elektronikai cikk: elekronika
  * Audio: audio
  * Video: video
  * Telefon: telefon
  * Tablet: tablet
* Gépek: gepek
  * Háztartási gép: haztartasi-gep
  * Munkagép: munkagep
  * Szerszám: szerszam
* Oktatás: oktatas
  * Tanfolyam: tanfolyam
  * Korrepetálás: korrepetalas
  * Egyéb: oktatas-egyeb
* Állat, Növény: allat-noveny
  * Háziállat: haziallat
  * Haszonállat: haszonallat
  * Növény: noveny
* Ideiglenes: ideiglenes
  * Adó 1%: ado-1-szazaleka
  * Valentin nap: valentin-nap
  * Farsang: farsang
  * Húsvét: husvet
  * Karácsony: karacsony
  * Szilveszter: szilveszter

#Helységek listája
Az alábbi lista tartalmazza a helységek kódjait, amiket az API hivásokban kell használni.

* Magyarország: magyarorszag
  * Budapest: budapest
    * Bp I. kerület: 1-kerulet
    * Bp II. kerület: 2-kerulet
    * Bp III. kerület: 3-kerulet
    * Bp IV. kerület: 4-kerulet
    * Bp V. kerület: 5-kerulet
    * Bp VI. kerület: 6-kerulet
    * Bp VII. kerület: 7-kerulet
    * Bp VIII. kerület: 8-kerulet
    * Bp IX. kerület: 9-kerulet
    * Bp X. kerület: 10-kerulet
    * Bp XI. kerület: 11-kerulet
    * Bp XII. kerület: 12-kerulet
    * Bp XIII. kerület: 13-kerulet
    * Bp XIV. kerület: 14-kerulet
    * Bp XV. kerület: 15-kerulet
    * Bp XVI. kerület: 16-kerulet
    * Bp XVII. kerület: 17-kerulet
    * Bp XVIII. kerület: 18-kerulet
    * Bp XIX. kerület: 19-kerulet
    * Bp XX. kerület: 20-kerulet
    * Bp XXI. kerület: 21-kerulet
    * Bp XXII. kerület: 22-kerulet
    * Bp XXIII. kerület: 23-kerulet
  * Bács-Kiskun megye: bacs-kiskun-megye
    * Kiskunhalas és környéke: kiskunhalas
    * Kiskunfélegyháza és környéke: kiskunfelegyhaza
    * Kecskemét és környéke: kecskemet
    * Baja és környéke: baja
  * Baranya megye: baranya-megye
    * Pécs és környéke: pecs
    * Mohács és környéke: mohacs
    * Szigetvár és környéke: szigetvar
  * Békés megye: bekes-megye
    * Békéscsaba és környéke: bekescsaba
    * Szeghalom és környéke: szeghalom
    * Gyomaendrőd és környéke: gyomaendrod
    * Szarvas és környéke: szarvas
    * Orosháza és környéke: oroshaza
    * Mezőhegyes és környéke: mezohegyes
  * Borsod-Abaúj-Zemplén megye: borsod-abauj-zemplen-megye
    * Miskolc és környéke: miskolc
    * Ózd és környéke: ozd
    * Sátoraljaújhely és környéke: satoraljaujhely
    * Mezőkövesd és környéke: mezokovesd
    * Tiszaújváros és környéke: tiszaujvaros
  * Csongrád megye: csongrad-megye
    * Szeged és környéke: szeged
    * Hódmezővásárhely és környéke: hodmezovasarhely
    * Szentes és környéke: szentes
    * Kistelek és környéke: kistelek
  * Fejér megye: fejer-megye
    * Székesfehérvár és környéke: szekesfehervar
    * Dunaújváros és környéke: dunaujvaros
    * Enying és környéke: enying
    * Bicske és környéke: bicske
  * Győr-Moson-Sopron megye: gyor-moson-sopron-megye
    * Győr és környéke: gyor
    * Sopron és környéke: sopron
    * Csorna és környéke: csorna
    * Mosonmagyaróvár és környéke: mosonmagyarovar
  * Hajdú-Bihar megye: hajdu-bihar-megye
    * Debrecen és környéke: debrecen
    * Polgár és környéke: polgar
    * Püspökladány és környéke: puspokladany
  * Heves megye: heves-megye
    * Eger és környéke: eger
    * Gyöngyös és környéke: gyongyos
    * Füzesabony és környéke: fuzesabony
  * Jász-Nagykun-Szolnok megye: jasz-nagykun-szolnok-megye
    * Szolnok és környéke: szolnok
    * Jászberény és környéke: jaszbereny
    * Kunhegyes és környéke: kunhegyes
    * Mezőtúr és környéke: mezotur
    * Kunszentmárton és környéke: kunszentmarton
  * Komárom-Esztergom megye: komarom-esztergom-megye
    * Tatabánya és környéke: tatabanya
    * Komárom és környéke: komarom
    * Esztergom és környéke: esztergom
  * Nógrád megye: nograd-megye
    * Salgótarján és környéke: salgotarjan
    * Rétság és környéke: retsag
    * Szécsény és környéke: szecseny
  * Pest megye: pest-megye
    * Vác és környéke: vac
    * Gödöllő és környéke: godollo
    * Cegléd és környéke: cegled
    * Érd és környéke: erd
    * Dabas és környéke: dabas
  * Somogy megye: somogy-megye
    * Kaposvár és környéke: kaposvar
    * Barcs és környéke: barcs
    * Csurgó és környéke: csurgo
    * Marcali és környéke: marcali
    * Tab és környéke: tab
  * Szabolcs-Szatmár-Bereg megye: szabolcs-szatmar-bereg-megye
    * Nyíregyháza és környéke: nyiregyhaza
    * Kisvárda és környéke: kisvarda
    * Mátészalka és környéke: mateszalka
  * Tolna megye: tolna-megye
    * Szekszárd és környéke: szekszard
    * Dombóvár és környéke: dombovar
    * Tamási és környéke: tamasi
    * Paks és környéke: paks
  * Vas megye: vas-megye
    * Szombathely és környéke: szombathely
    * Kőszeg és környéke: koszeg
    * Csepreg és környéke: csepreg
    * Sárvár és környéke: sarvar
    * Celldömölk és környéke: celldomolk
    * Körmend és környéke: kormend
    * Szentgotthárd és környéke: szentgotthard
  * Veszprém megye: veszprem-megye
    * Veszprém és környéke: veszprem
    * Tapolca és környéke: tapolca
    * Pápa és környéke: papa
    * Várpalota és környéke: varpalota
    * Balatonfüred és környéke: balatonfured
  * Zala megye: zala-megye
    * Zalaegerszeg és környéke: zalaegerszeg
    * Nagykanizsa és környéke: nagykanizsa
    * Lenti és környéke: lenti
    * Keszthely és környéke: keszthely
    * Zalaszentgrót és környéke: zalaszentgrot
* Ausztria: ausztria
* Horvátország: horvatorszag
* Szerbia: szerbia
* Szlovénia: szlovenia
* Szlovákia: szlovakia
* Románia: romania
* Ukrajna: ukrajna
* Egyéb külföld: kulfold-egyeb
