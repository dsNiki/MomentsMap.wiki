# Nem funkcionális követelmények

A nem funkcionális követelmények a GeoPhoto alkalmazás minőségi jellemzőit, technológiai korlátait, használhatóságát, adatkezelését és karbantarthatóságát határozzák meg.

## Platform és kompatibilitás

| Azonosító | Követelmény | Prioritás |
|---|---|---|
| NFK-01 | Az alkalmazás elsődleges célplatformja Android. | Kötelező |
| NFK-02 | Az alkalmazás mobiltelefon kijelzőjére optimalizált, álló tájolású felületet biztosítson. | Kötelező |
| NFK-03 | Az alkalmazás a fejlesztés és bemutatás során legalább egy valós Android készüléken tesztelve legyen. | Kötelező |
| NFK-04 | Az alkalmazásnak nem kötelező iOS rendszeren futnia. | Kötelező |

## Használhatóság és felület

| Azonosító | Követelmény | Prioritás |
|---|---|---|
| NFK-05 | A felhasználó legfeljebb három fő lépésben elérhesse az új fénykép hozzáadását a főképernyőről. | Kötelező |
| NFK-06 | A térképes és listás nézet között a felhasználó közvetlenül válthasson. | Kötelező |
| NFK-07 | A felület a térképi ikonokat, műveleti gombokat és szűrőket következetes megnevezéssel és vizuális stílussal jelenítse meg. | Kötelező |
| NFK-08 | Az alkalmazás kezelhető hibaüzenetet jelenítsen meg hiányzó kamera-, galéria- vagy helyhozzáférési engedély esetén. | Kötelező |
| NFK-09 | Az alkalmazás egyértelműen jelezze, ha egy fénykép GPS-adat hiányában nem jeleníthető meg a térképen. | Kötelező |
| NFK-10 | Az alkalmazás megerősítő párbeszédablakot jelenítsen meg adatok törlése vagy nem mentett módosítások elvetése előtt. | Kötelező |

## Teljesítmény

| Azonosító | Követelmény | Prioritás |
|---|---|---|
| NFK-11 | Az alkalmazás normál mennyiségű, legfeljebb 500 mentett fényképet tartalmazó demóadatbázis mellett a fő nézeteket és listákat legfeljebb 2 másodpercen belül jelenítse meg átlagos Android készüléken. | Kötelező |
| NFK-12 | A címke-, kategória-, dátum- és sugár alapú keresés legfeljebb 2 másodpercen belül adjon találati eredményt legfeljebb 500 fénykép esetén. | Kötelező |
| NFK-13 | A térképi markerek betöltése ne akadályozza meg a felhasználói felület alapvető használatát. | Kötelező |
| NFK-14 | A fénykép-előnézetek megjelenítése bélyegképek használatával történjen, hogy a nagy képfájlok ne okozzanak szükségtelen memóriahasználatot. | Magas prioritású |

A számértékekkel csak akkor maradj, ha a tanárod szereti a mérhető követelményeket; általában ez kifejezetten jó. Ha túl erősnek érzed az „500 fénykép, 2 másodperc” vállalást, írd „100 fénykép, 3 másodperc” formában. Egyedi félévi projektnél a 100–500 rekordos demóadatmennyiség reális.

## Adatkezelés és adatvédelem

| Azonosító | Követelmény | Prioritás |
|---|---|---|
| NFK-15 | A fényképekhez tartozó metaadatok helyi SQLite-adatbázisban tárolódjanak. | Kötelező |
| NFK-16 | Az alkalmazás ne töltsön fel fényképeket vagy személyes helyadatokat külső szerverre a felhasználó külön művelete nélkül. | Kötelező |
| NFK-17 | Az alkalmazás csak a szükséges Android jogosultságokat kérje: kamera, galéria/médiatár és helyhozzáférés. | Kötelező |
| NFK-18 | A felhasználó megtagadhassa a kamera-, galéria- vagy helyhozzáférési engedélyeket; az alkalmazás ilyenkor megfelelő, biztonságos alternatívát vagy tájékoztatást adjon. | Kötelező |
| NFK-19 | Az alkalmazás a felhasználó kifejezett művelete nélkül ne módosítsa vagy törölje az eredeti fényképfájlt a készülék galériájából. | Kötelező |
| NFK-20 | A GPS-koordináta nélküli fényképekhez a felhasználó manuálisan rendelhet helyet. | Kötelező |
| NFK-21 | A metaadat-export, ha elkészül, csak felhasználói kezdeményezésre történhet. | Opcionális |

A helyi, perzisztens SQLite-alapú tárolás megvalósítható Expo környezetben az `expo-sqlite` könyvtárral. [211][212]

## Megbízhatóság és hibakezelés

| Azonosító | Követelmény | Prioritás |
|---|---|---|
| NFK-22 | Az alkalmazás ne omoljon össze, ha a kiválasztott fénykép nem tartalmaz EXIF-metaadatokat. | Kötelező |
| NFK-23 | Az alkalmazás kezelje, ha a fénykép nem tartalmaz GPS-koordinátát. | Kötelező |
| NFK-24 | Az alkalmazás kezelje az adatbázismentési hibát, és sikertelen mentés esetén ne jelenítsen meg sikeres mentésről szóló üzenetet. | Kötelező |
| NFK-25 | Érvénytelen keresési feltételek esetén az alkalmazás magyarázó hibaüzenetet jelenítsen meg. | Kötelező |
| NFK-26 | A fénykép törlése csak felhasználói megerősítés után történjen. | Kötelező |
| NFK-27 | A helyi adatoknak az alkalmazás újraindítása után is elérhetőknek kell maradniuk. | Kötelező |

## Karbantarthatóság és kódminőség

| Azonosító | Követelmény | Prioritás |
|---|---|---|
| NFK-28 | A forráskód TypeScript nyelven készüljön. | Kötelező |
| NFK-29 | A projekt React Native és Expo környezetben készüljön. | Kötelező |
| NFK-30 | A projekt Git verziókövetést használjon, és GitHub repositoryban legyen tárolva. | Kötelező |
| NFK-31 | A fejlesztési feladatok GitHub Issues segítségével legyenek nyomon követhetők. | Kötelező |
| NFK-32 | A projektben ESLint és Prettier segítse az egységes kódstílust. | Magas prioritású |
| NFK-33 | Az üzleti logika és térbeli keresési algoritmusok elkülönített, tesztelhető szolgáltatási vagy segédfüggvény rétegben legyenek. | Kötelező |
| NFK-34 | A projekt fő komponensei, adatmodellje és külső függőségei dokumentálva legyenek a Wiki-ben vagy README-ben. | Kötelező |

## Tesztelhetőség

| Azonosító | Követelmény | Prioritás |
|---|---|---|
| NFK-35 | Az alkalmazás üzleti logikájához egységtesztek készüljenek. | Kötelező |
| NFK-36 | Külön egységteszt fedje le a sugár alapú távolságvizsgálatot. | Kötelező |
| NFK-37 | Külön egységteszt fedje le a címke- és dátumszűrés logikáját. | Kötelező |
| NFK-38 | Külön egységteszt fedje le az EXIF-adatok hiányának kezelését. | Kötelező |
| NFK-39 | Poligonalapú keresés megvalósítása esetén külön egységteszt fedje le a pont–poligon vizsgálatot. | Magas prioritású |
| NFK-40 | A tesztek futtatása dokumentált parancssori utasítással történjen. | Kötelező |