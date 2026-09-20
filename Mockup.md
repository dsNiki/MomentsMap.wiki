# Felületterv

A MomentsMap alkalmazás felületterve Penpot segítségével készült. ([penpot projekt](https://design.penpot.app/#/view?file-id=d8ac01df-6646-81d2-8008-a9931d4e3c5f&page-id=d8ac01df-6646-81d2-8008-a9931d4e3c60&section=interactions&index=0&share-id=af51299e-1414-4980-9e03-3eedef2ebd17)) A mockup az Androidos mobilalkalmazás fő funkcióinak tervezett felületeit mutatja be.

Az alkalmazás célja, hogy a felhasználó geotagelt fényképeket készíthessen vagy tölthessen fel, azokat címkékkel és kategóriákkal rendszerezhesse, majd térképen, listában, valamint tematikus és térbeli szűrők segítségével böngészhesse.

A felületterv elsődleges nézetei:
- Listás fotóböngésző
- Interaktív térképes nézet és fotóklaszterek
- Szűrőpanel
- Új fénykép hozzáadása kamerából vagy galériából
- Fénykép részletes adatlapja

## Fotók listás nézete

A listás nézet a térképen megjelenített vagy a keresési feltételek alapján megtalált fényképeket rácsos elrendezésben jeleníti meg. A felhasználó a felső keresőmezőben szöveges keresést indíthat, illetve a **Map** és **List** vezérlőkkel válthat a térképes és a listás megjelenítés között.

Az alsó **Filters** gomb segítségével a felhasználó címke, kategória, időintervallum és térbeli feltételek alapján szűkítheti a találatokat. A jobb alsó kameraikon új fénykép hozzáadását indítja.

A képernyő az alábbi funkcionális igényeket támogatja:
- Fényképek listás megjelenítése
- Térképes és listás nézet közötti váltás
- Szöveges keresés
- Szűrők elérése
- Új fénykép hozzáadása

<img width="387" height="706" alt="Images_List_Page" src="https://github.com/user-attachments/assets/ce157043-fdf2-4fae-bac0-9fa18b1c6651" />

## Térképes nézet és klaszterezés

A térképes nézet a GPS-koordinátával rendelkező fényképeket földrajzi pontokként jeleníti meg. Egyedi fényképek esetén külön marker látható, míg az egymáshoz közel található fényképek klasztermarkerbe rendeződnek.

A klasztermarker száma jelzi a hozzá tartozó fényképek mennyiségét. Nagyításkor a klaszterek kisebb csoportokra vagy egyedi fényképmarkerekre bonthatók. Ez megakadályozza, hogy sok, egymáshoz közeli fotó esetén a térkép zsúfolttá váljon.

A térképes felület a következő térinformatikai funkciókhoz kapcsolódik:
- Geotagelt fényképek pontszerű megjelenítése
- Fényképek földrajzi elhelyezkedésének vizsgálata
- Közeli fényképek klaszterezése
- Szűrt találatok térképi megjelenítése
- Térképi navigáció és nagyítás

<img width="390" height="717" alt="MapPage" src="https://github.com/user-attachments/assets/31c5d47e-85d4-41a6-9fd4-be287f511deb" />

## Szűrőpanel

A szűrőpanel teszi lehetővé a fényképek tematikus, időbeli és térbeli keresését. A felhasználó több szűrőfeltételt is egyszerre beállíthat; az alkalmazás csak azoknak a fényképeknek a találatait jeleníti meg, amelyek minden aktív feltételnek megfelelnek.

A tervezett szűrési lehetőségek:
- **Címkék:** például `ride`, `school`, `vacation` vagy `food`
- **Kategória:** például tájkép, Budapest vagy egyéb kategória
- **Időintervallum:** kezdő és záró dátum megadásával
- **Sugár alapú térbeli keresés:** egy kijelölt középpont és megadott kilométeres sugár alapján

A sugár alapú keresésnél a rendszer a fényképek koordinátáit összeveti a kiválasztott középponttal. Csak azok a képek jelennek meg találatként, amelyek a beállított körön belül helyezkednek el.

A **Reset** gomb minden aktív szűrőt töröl, a **Hide** gomb pedig bezárja a szűrőpanelt anélkül, hogy megváltoztatná a korábban beállított szűrőfeltételeket.

<img width="380" height="700" alt="NewFiltersPage" src="https://github.com/user-attachments/assets/8b1dfb43-3adf-4608-b559-3b4b54005aa3" />

## Új fénykép hozzáadása

Az új fénykép hozzáadása egy modális ablakból indítható. A felhasználó két lehetőség közül választhat:

- **Camera:** új fényképet készít az eszköz kamerájával
- **Gallery:** kiválaszt egy korábban elkészített képet a készülék galériájából

A kép kiválasztása vagy elkészítése után az alkalmazás feldolgozza az elérhető EXIF-metaadatokat. A feldolgozás célja elsősorban a fénykép készítési idejének, GPS-koordinátáinak és – amennyiben rendelkezésre áll – készítési irányának kiolvasása.

Ha a fénykép nem tartalmaz helyadatot, a felhasználó később manuálisan is kijelölheti a készítés helyét a térképen.

<img width="387" height="702" alt="new_photo" src="https://github.com/user-attachments/assets/5c85e234-c156-4da5-94b4-f0493f39dd6c" />

## Fénykép adatainak hozzáadása és szerkesztése

A fénykép kiválasztása vagy elkészítése után az alkalmazás egy szerkesztőfelületet jelenít meg. Ezen a felhasználó ellenőrizheti az automatikusan kiolvasott metaadatokat, valamint megadhatja vagy módosíthatja a fénykép leíró és térbeli adatait.

A felület célja, hogy a fényképből kereshető, térképen megjeleníthető fotóobjektum jöjjön létre. A mentés után a fénykép URI-ja és az összes kapcsolódó metaadata a helyi adatbázisban tárolódik.

<img width="382" height="702" alt="AddPhotoPage" src="https://github.com/user-attachments/assets/f786da38-2cc6-42ab-ad44-ac5f63d30cc0" />

## Fénykép részletes adatlapja

A részletes adatlap egy kiválasztott fénykép vizuális és térbeli metaadatait jeleníti meg. A képernyőn látható a fénykép előnézete, címe, készítési ideje, technikai adatai, GPS-koordinátái, leírása és címkéi.

A tervezett megjelenített adatok:
- Fénykép címe vagy fájlneve
- Készítés dátuma és időpontja
- Felbontás
- Rekeszérték, záridő és ISO-érték, ha elérhetők
- Földrajzi szélesség és hosszúság
- Készítési irány, ha rendelkezésre áll
- Leírás
- Címkék

A képernyőn található műveletek:
- **Show on map:** a térképes nézet a fénykép koordinátájára ugrik, és kiemeli a fényképet
- **Export:** a fényképhez tartozó metaadatok vagy keresési eredmény exportálását indítja
- **Delete:** törli a fénykép alkalmazásban tárolt rekordját, a törlés előtt megerősítést kérve
- **Add tag:** új címke hozzárendelése a fényképhez

<img width="382" height="707" alt="Photo_Details_Page" src="https://github.com/user-attachments/assets/eba9fbb5-060e-4dd7-b4fa-7c3da9b34188" />


## Tervezett felhasználói folyamat

A felhasználó a térképes vagy listás főnézetből új fényképet ad hozzá. A kiválasztott vagy elkészített képet az alkalmazás feldolgozza, kiolvassa a rendelkezésre álló EXIF-metaadatokat, majd lehetővé teszi a címkék, kategória, leírás és – szükség esetén – manuális helyadat megadását.

Mentés után a fénykép a helyi adatbázisban tárolódik. Amennyiben rendelkezik koordinátákkal, megjelenik a térképes nézetben is. A felhasználó később címke, kategória, időintervallum és sugár alapú térbeli feltétel alapján kereshet a fényképek között, az eredményeket pedig térképen vagy listában tekintheti meg.
