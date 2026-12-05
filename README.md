# Váradi Fórum

Magyar nyelvű, sötét-kék témájú közösségi fórum hét fő résszel. A projekt valódi Express API-t, PostgreSQL-adatbázist, szerveroldali munkameneteket és Socket.IO-alapú élő chatet tartalmaz.

## Technológia

- Node.js 26 LTS
- Express 5
- PostgreSQL
- Socket.IO
- Szerveroldali munkamenet PostgreSQL-tárolóval
- Sózott `scrypt` jelszókivonat
- Helmet biztonsági fejlécek, CSRF-védelem és sebességkorlátozás

## Funkciók

- Pontosan hét fórumrész: Történet, Véleménynyilvánítás, Számítástechnika, Promtok, Bejelentések, Chat, Munkakeresés és Barátkeresés.
- Regisztráció becenévvel és életkorral. Születési dátumot nem kér; a pontos életkor csak a regisztráció ellenőrzésekor szerepel, az adatbázisba korcsoport kerül (`13-15`, `16-17`, `18+`).
- Opcionális e-mail-cím kizárólag jelszó-visszaállításhoz.
- Belépés, kijelentkezés, jelszó-visszaállítás és fiókbeállítások.
- Témák, hozzászólások, keresés és bejelentési rendszer.
- Valós idejű közös chat, online létszám, gépelési jelzés, válasz és moderáció.
- Tulajdonos / adminisztrátor / felhasználó szerepkörök; a tulajdonosi szerepkört csak az egyszeri parancssori létrehozás adhatja ki.
- Szerveroldali jogosultság-ellenőrzés a bejegyzéseknél, moderációs műveleteknél és képfeltöltésnél.
- A képfeltöltés csak adminisztrátornak és tulajdonosnak engedélyezett a Számítástechnika, Bejelentések és Chat részekben.
- A promptok függőben maradnak; emberi adminisztrátori döntés kell a közzétételhez.

## Követelmények

- Node.js 26 LTS és npm
- Docker Desktop (a legegyszerűbb helyi PostgreSQL-indításhoz), vagy saját PostgreSQL 15+

## Telepítés Windows alatt

1. Telepítsd a Node.js 26 LTS-t és a Docker Desktopot.
2. Csomagold ki a projektet egy mappába.
3. Nyiss terminált a projekt mappájában.
4. Másold le a környezeti mintát:

   **PowerShell:**
   ```powershell
   Copy-Item .env.example .env
   ```

5. Nyisd meg a `.env` fájlt, és állítsd be legalább a `SESSION_SECRET`, `OWNER_USERNAME`, `OWNER_PASSWORD` és `OWNER_AGE_BAND` értékeket. A `SESSION_SECRET` legyen hosszú, véletlen, legalább 48 karakteres titok. Az `OWNER_EMAIL` opcionálisan megadható a tulajdonosi jelszó-visszaállításhoz. Az `OWNER_AGE_BAND` a tulajdonos valódi korcsoportja legyen: `13-15`, `16-17` vagy `18+`. Ne használj minta-jelszót éles oldalon.
6. Indítsd el az adatbázist:

   ```powershell
   docker compose up -d adatbazis
   ```

7. Telepítsd a csomagokat:

   ```powershell
   npm install
   ```

8. Hozd létre az adatbázis tábláit:

   ```powershell
   npm run db:init
   ```

9. Hozd létre az első tulajdonosi fiókot:

   ```powershell
   npm run owner:create
   ```

10. Indítsd el a fórumot:

   ```powershell
   npm start
   ```

11. Nyisd meg: `http://localhost:3000`

A tulajdonosi fiók létrehozását csak egyszer végezd el. A `OWNER_USERNAME` a belépési becenév, nem kötelező a valódi név használata.

## E-mailes jelszó-visszaállítás

A `.env` fájlban állítsd be az `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASSWORD` és `MAIL_FROM` értékeket. E-mail-küldés nélkül fejlesztői módban a visszaállító hivatkozás a szerver naplójába kerül. Éles módban SMTP nélkül a visszaállító e-mail nem küldhető el.

## Promptok automatikus előszűrése

A promptok mindig `pending` állapotba kerülnek, tehát egyetlen automatikus ajánlás sem publikálja őket emberi döntés nélkül. Alapértelmezésben nincs bekötve külső AI-szolgáltatás; ilyenkor az alkalmazás ezt egyértelműen jelzi, és emberi ellenőrzésre vár.

Külső ellenőrző bekapcsolásához állítsd be a `PROMPT_REVIEW_URL` és `PROMPT_REVIEW_TOKEN` változókat. A végpontnak JSON POST kérést kell fogadnia a `title`, `body` és `checks` mezőkkel, és az alábbi JSON-alak egyikét kell visszaadnia:

```json
{
  "recommendation": "ajanlott",
  "summary": "A prompt témába illik, érthető, és nem találtam nyilvánvaló problémát."
}
```

Az elfogadott ajánlások: `ajanlott`, `elutasitasra_javasolt`, `emberi_ellenorzes`. A szolgáltatásnak biztonságos, adatvédelmileg megfelelő végpontnak kell lennie; a beküldött prompt szövege eljut ehhez a szolgáltatóhoz. Az adminisztrátorok minden esetben maguk hozzák meg a végső döntést.

## Élesítés előtti kötelező feladatok

Ez egy telepíthető teljes projektalap és nem egy már publikusan üzemelő weboldal. Nyilvános működéshez saját szerver/tárhely, PostgreSQL, HTTPS-domain és a titkok biztonságos beállítása szükséges.

- Állítsd `NODE_ENV=production` értékre, és add meg a pontos HTTPS `APP_ORIGIN` címet.
- Állíts be erős, egyedi `SESSION_SECRET` és adatbázis-jelszót. Ne töltsd fel a `.env` fájlt GitHubra.
- HTTPS mögött futtasd; a biztonságos munkamenet-süti éles módban `Secure` jelölést kap.
- Állíts be rendszeres PostgreSQL- és feltöltött képfájl-mentést, és próbáld ki a visszaállítást.
- Állíts be SMTP-t, felügyeletet, naplózást és szükség esetén CAPTCHA / botvédelmi szolgáltatást.
- A közösség tényleges üzemeltetése előtt készíts jogilag ellenőrzött adatkezelési tájékoztatót, felhasználási feltételeket, adatmegőrzési és törlési folyamatot. A mintaoldali tájékoztató nem helyettesít jogi ellenőrzést.
- Kiskorú felhasználókkal működő nyilvános közösséghez szükséges megfelelő felnőtt felügyelet, jelentéskezelés és egyértelmű eszkalációs folyamat.

## Mentés

A PostgreSQL mentése például:

```bash
pg_dump "$DATABASE_URL" --format=custom --file=varadi-forum-mentes.dump
```

A `uploads/` mappát külön is mentsd, mert a képfájlok helyben tárolódnak. Visszaállítás előtt állítsd le az alkalmazást, majd a PostgreSQL `pg_restore` eszközével állítsd vissza az adatbázist, és másold vissza az `uploads/` mappát.

## Ellenőrzés

```bash
npm run check
```

Ez a JavaScript-fájlok szintaktikai ellenőrzését végzi. A teljes működés teszteléséhez indítsd el a PostgreSQL-adatbázist, futtasd a telepítési lépéseket, és próbáld ki a fiókokat külön felhasználó/adminisztrátor szerepkörrel.
