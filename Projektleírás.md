# MomentsMap

A MomentsMap egy Androidos mobilalkalmazás, amely geotagelt fényképek személyes gyűjtését, rendszerezését és térbeli böngészését támogatja. A felhasználó új fényképet készíthet az eszköz kamerájával, vagy meglévő képet választhat a galériából. A hozzáadott képekből az alkalmazás kiolvassa a rendelkezésre álló EXIF-metaadatokat, például a készítés idejét.

A felhasználó a fényképekhez hozáadhat címet, leírást, tageket és kategóriát. GPS koordináta hiányában a fénykép helye manuálisan is megadható vagy módosítható. A fényképekhez tartozó adatok helyi adatbázisban tárolódnak, így az alkalmazás internetkapcsolat nélkül is képes kezelni a korábban felvitt fotókat és azok metaadatait.

A koordinátával rendelkező fényképek térképen jelennek meg. A sok, egymáshoz közel található fénykép áttekinthető kezelését klaszterezett markermegjelenítés segíti. A felhasználó a fényképek között listás és térképes nézetben is böngészhet.

## Problémafelvetés

A telefonokon tárolt fényképek jellemzően időrendben vagy a készülék által létrehozott albumokban jelennek meg. Ez néha megnehezíti a felhasználó számára, hogy bizonyos képeket megtaláljon visszamenőleg, a készített képek idővel könyen "elveszhetnek" a sok többi között.

A MomentsMap célja, hogy a fényképekhez kapcsolódó földrajzi koordinátákat, időbeli adatokat és címkéket egységesen kezelje, majd ezek alapján kereshetővé és térképen vizualizálhatóvá tegye a gyűjteményt, ezzel segítve a felhasználót.

## Cél

A projekt célja egy olyan mobilalkalmazás megvalósítása, amely a fényképekhez kapcsolódó térbeli és időbeli metaadatokat helyileg tárolja, valamint lehetővé teszi azok térképes megjelenítését és keresését.

## Célfelhasználó

Az alkalmazás elsődleges célfelhasználója olyan android rendszerrel rendelkező mobil felhasználó, aki saját fényképeit nemcsak időrendben, hanem hely és téma szerint is szeretné rendszerezni és visszakeresni.

A projekt demonstrációjához a saját, GPS-adatokat tartalmazó vagy manuálisan geotagelt tesztfotók használhatók.

## A projekt részei

- Fényképek készítése a mobiltelefon kamerájával.
- Meglévő fényképek kiválasztása a készülék galériájából.
- EXIF-metaadatok kiolvasása, amennyiben azok elérhetők.
- Fényképekhez tartozó dátum, idő, GPS-koordináta és opcionális készítési irány kezelése.
- Címek, leírások, kategóriák és címkék kezelése.
- Manuális helymegadás térképi kijelöléssel GPS-adat hiányában.
- Fényképek és metaadataik helyi SQLite-adatbázisban való tárolása.
- Fényképek listás és térképes megjelenítése.
- Közeli fényképek klaszterezett megjelenítése a térképen.
- Címke, kategória és időintervallum szerinti keresés.
- Sugár alapú térbeli keresés.
- Poligon alapú térbeli keresés.
- Fényképadatok szerkesztése és törlése.

## A projekt korlátai

- Az alkalmazás elsődleges célplatformja Android.
- Az alkalmazás személyes, egy felhasználós fotógyűjteményt kezel.
- Nem cél felhasználói fiókok, bejelentkezés vagy több eszköz közötti szinkronizáció megvalósítása.
- Nem cél felhőalapú vagy közösségi fotómegosztó funkció kialakítása.
- A képek alapvetően a készüléken maradnak; a rendszer a képek URI-ját és metaadatait tárolja.
- GPS-koordináta nélküli fénykép is menthető, de nem jeleníthető meg térképi pontként és nem szerepelhet térbeli keresési találatként.
- Az EXIF-adatok tényleges elérhetősége a fénykép eredetétől, a készüléktől és a korábbi megosztási vagy szerkesztési lépésektől függ.
- A fényképek metaadatainak exportálása opcionális.
