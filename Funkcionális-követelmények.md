# Funkcionális követelmények

A funkcionális követelmények azt határozzák meg, hogy a MomentsMap alkalmazás milyen funkciókat biztosít a felhasználó számára.

A követelmények prioritása:

- **Kötelező:** az első működőképes verzió része.
- **Magas prioritású:** a feladatkiírásban szerepel, de a kötelező alapverzió stabil elkészülése után valósul meg.
- **Opcionális:** a projekt későbbi bővítési lehetősége.

## Fotók hozzáadása

| Azonosító | Követelmény | Prioritás |
|---|---|---|
| FK-01 | Az alkalmazás tegye lehetővé új fénykép készítését a készülék kamerájával. | Kötelező |
| FK-02 | Az alkalmazás tegye lehetővé meglévő fénykép kiválasztását a készülék galériájából. | Kötelező |
| FK-03 | A felhasználó a fénykép kiválasztása vagy elkészítése után előnézetben ellenőrizhesse a képet mentés előtt. | Kötelező |
| FK-04 | A felhasználó megszakíthassa a kép kiválasztását vagy elkészítését anélkül, hogy az alkalmazás új fotórekordot hozna létre. | Kötelező |
| FK-05 | A felhasználó lecserélhesse a még nem mentett kiválasztott fényképet. | Kötelező |

## Metaadatok kezelése

| Azonosító | Követelmény | Prioritás |
|---|---|---|
| FK-06 | Az alkalmazás olvassa ki a kiválasztott fénykép elérhető EXIF-metaadatait. | Kötelező |
| FK-07 | Az alkalmazás jelenítse meg és tárolja a fénykép készítési dátumát és időpontját, ha ezek az EXIF-adatok elérhetők. | Kötelező |
| FK-08 | Az alkalmazás jelenítse meg és tárolja a fénykép GPS-koordinátáit, ha azok az EXIF-adatokban elérhetők. | Kötelező |
| FK-09 | Az alkalmazás tárolja a fénykép készítési irányát, ha az EXIF-adatokban elérhető. | Magas prioritású |
| FK-10 | Az alkalmazás jelenítse meg a kép felbontását és az elérhető technikai kameraadatokat, például rekeszértéket, záridőt, ISO-értéket és fókusztávolságot. | Opcionális |
| FK-11 | A felhasználó kézzel megadhassa vagy módosíthassa a fénykép készítésének dátumát és időpontját. | Kötelező |
| FK-12 | A felhasználó térképi kijelöléssel kézzel megadhassa vagy módosíthassa a fénykép GPS-koordinátáit. | Kötelező |
| FK-13 | A fénykép GPS-koordináták nélkül is menthető legyen. | Kötelező |

## Címkék és leíró adatok

| Azonosító | Követelmény | Prioritás |
|---|---|---|
| FK-14 | A felhasználó címet adhasson a fényképhez. | Kötelező |
| FK-15 | A felhasználó szabad szöveges leírást adhasson a fényképhez. | Kötelező |
| FK-16 | A felhasználó egy kategóriát rendeljen a fényképhez. | Kötelező |
| FK-17 | A felhasználó több címkét rendeljen egy fényképhez. | Kötelező |
| FK-18 | Az alkalmazás ugyanazt a címkét ne engedje többször hozzárendelni ugyanahhoz a fényképhez. | Kötelező |
| FK-19 | A felhasználó később módosíthassa vagy eltávolíthassa a fénykép címét, leírását, kategóriáját és címkéit. | Kötelező |

## Helyi tárolás és fotókezelés

| Azonosító | Követelmény | Prioritás |
|---|---|---|
| FK-20 | Az alkalmazás tárolja a fénykép helyi URI-ját és a hozzá kapcsolódó metaadatokat a helyi adatbázisban. | Kötelező |
| FK-21 | Az alkalmazás újraindítása után a korábban mentett fotórekordok és metaadatok továbbra is elérhetők legyenek. | Kötelező |
| FK-22 | A felhasználó listás nézetben böngészhesse a mentett fényképeket. | Kötelező |
| FK-23 | A felhasználó megnyithassa egy kiválasztott fénykép részletes adatlapját. | Kötelező |
| FK-24 | A felhasználó szerkeszthesse egy mentett fénykép metaadatait. | Kötelező |
| FK-25 | A felhasználó törölhesse egy mentett fénykép alkalmazásban tárolt rekordját. | Kötelező |
| FK-26 | Az alkalmazás törlés előtt kérjen megerősítést. | Kötelező |
| FK-27 | Az alkalmazás ne törölje automatikusan az eredeti fényképfájlt a készülék galériájából. | Kötelező |

## Térképes megjelenítés

| Azonosító | Követelmény | Prioritás |
|---|---|---|
| FK-28 | Az alkalmazás jelenítse meg térképen azokat a mentett fényképeket, amelyek rendelkeznek GPS-koordinátákkal. | Kötelező |
| FK-29 | Egy fénykép markerének kiválasztásakor az alkalmazás jelenítsen meg egy rövid előnézetet és alapvető metaadatokat. | Kötelező |
| FK-30 | A térképes felületen a felhasználó nagyíthasson, kicsinyíthessen és mozgathassa a térképet. | Kötelező |
| FK-31 | A felhasználó a fénykép részletes adatlapjáról a térképen megnyithassa és kiemelhesse a fénykép helyét. | Magas prioritású |
| FK-32 | Az alkalmazás a térképen egymáshoz közel elhelyezkedő fényképeket klaszterekbe rendezve jelenítse meg. | Kötelező |
| FK-33 | A klasztermarker jelezze a hozzá tartozó fényképek számát. | Magas prioritású |
| FK-34 | A térképi nagyítás változásakor a klaszterek egyedi markerekre vagy kisebb klaszterekre bonthatók legyenek. | Magas prioritású |

## Keresés és szűrés

| Azonosító | Követelmény | Prioritás |
|---|---|---|
| FK-35 | A felhasználó címke alapján szűrhessen a fényképek között. | Kötelező |
| FK-36 | A felhasználó kategória alapján szűrhessen a fényképek között. | Kötelező |
| FK-37 | A felhasználó kezdő és záró dátummal időintervallumot adhasson meg. | Kötelező |
| FK-38 | Az alkalmazás csak a megadott időintervallumban készült fényképeket jelenítse meg. | Kötelező |
| FK-39 | Az alkalmazás jelezze, ha a kezdő dátum későbbi a záró dátumnál. | Kötelező |
| FK-40 | A felhasználó térképen kijelölhessen egy középpontot térbeli kereséshez. | Kötelező |
| FK-41 | A felhasználó pozitív sugarat adhasson meg kilométerben. | Kötelező |
| FK-42 | Az alkalmazás csak azokat a koordinátával rendelkező fényképeket jelenítse meg, amelyek a középpont megadott sugarán belül helyezkednek el. | Kötelező |
| FK-43 | Az alkalmazás kezelje az érvénytelen térbeli keresési feltételeket, például a hiányzó középpontot vagy a nulla/negatív sugarat. | Kötelező |
| FK-44 | A felhasználó törölhesse egyszerre az összes aktív szűrőfeltételt. | Magas prioritású |
| FK-45 | Az alkalmazás a szűrt találatokat listás és térképes nézetben is jelenítse meg. | Kötelező |
| FK-46 | A felhasználó a térképen legalább három pontból zárt poligont jelölhessen ki. | Magas prioritású |
| FK-47 | Az alkalmazás csak a kijelölt poligonon belül elhelyezkedő fotópontokat jelenítse meg. | Magas prioritású |
| FK-48 | A rendszer jelezze, ha a poligon kijelöléséhez háromnál kevesebb pontot adtak meg. | Magas prioritású |

## Opcionális bővítések

| Azonosító | Követelmény | Prioritás |
|---|---|---|
| FK-49 | Az alkalmazás a fényképhez tartozó metaadatokat exportálhassa például JSON vagy CSV formátumban. | Opcionális |
| FK-50 | Az alkalmazás a koordináták alapján ember által olvasható helynevet tölthessen ki visszageokódolással. | Opcionális |
| FK-51 | Az alkalmazás a fényképek időrendjéből hozzávetőleges bejárt útvonalat jeleníthessen meg. | Opcionális |
| FK-52 | Az alkalmazás a készítési irány alapján a fénykép nézeti irányát is megjeleníthesse a térképen. | Opcionális |
| FK-53 | Az alkalmazás képes legyen az eredeti fényképfájl EXIF-metaadatait módosítani vagy kiegészíteni. | Opcionális |
