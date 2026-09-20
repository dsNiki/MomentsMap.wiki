# GeoPhoto

A GeoPhoto egy Androidos mobilalkalmazás, amely geotagelt fényképek személyes gyűjtését, rendszerezését és térbeli böngészését támogatja. A felhasználó új fényképet készíthet az eszköz kamerájával, vagy meglévő képet választhat a galériából. A kiválasztott képekhez az alkalmazás kiolvassa a rendelkezésre álló EXIF-metaadatokat, például a készítés idejét és a GPS-koordinátákat.

A felhasználó a fényképekhez címet, leírást, kategóriát és több címkét rendelhet. GPS-helyadat hiányában a fénykép helye manuálisan is megadható vagy módosítható. A fényképekhez tartozó adatok helyi adatbázisban tárolódnak, így az alkalmazás internetkapcsolat nélkül is képes kezelni a korábban felvitt fotókat és azok metaadatait.

A koordinátával rendelkező fényképek térképen jelennek meg. A sok, egymáshoz közel található fénykép áttekinthető kezelését klaszterezett markermegjelenítés segíti. A felhasználó a fényképek között listás és térképes nézetben is böngészhet.

## Problémafelvetés

A telefonokon tárolt fényképek jellemzően időrendben vagy a készülék által létrehozott albumokban jelennek meg. Ez megnehezíti azt, hogy a felhasználó földrajzi hely, témakör vagy egy konkrét terület alapján találjon meg korábbi fényképeket.

A GeoPhoto célja, hogy a fényképekhez kapcsolódó földrajzi koordinátákat, időbeli adatokat és címkéket egységesen kezelje, majd ezek alapján kereshetővé és térképen vizualizálhatóvá tegye a személyes fotógyűjteményt.

## Cél

A projekt célja egy olyan mobilalkalmazás megvalósítása, amely a fényképekhez kapcsolódó térbeli és tematikus metaadatokat helyileg tárolja, valamint lehetővé teszi azok térképes megjelenítését és összetett keresését.

## Célfelhasználó

Az alkalmazás elsődleges célfelhasználója olyan mobiltelefon-használó, aki saját fényképeit nemcsak időrendben, hanem hely, téma és idő alapján is szeretné rendszerezni és visszakeresni.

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

## Térinformatikai jelleg

A GeoPhoto térinformatikai alkalmazás, mivel a fényképekhez földrajzi koordináták tartoznak, amelyek térbeli pontobjektumként kezelhetők. Az alkalmazás a pontadatokat térképen jeleníti meg, és térbeli feltételekkel szűri.

A projekt fő térinformatikai elemei:

- A fényképek GPS-koordinátáinak pontgeometriaként való kezelése.
- A fotópontok térképi megjelenítése.
- A közeli fényképek térképi klaszterezése.
- Távolságszámítás egy kiválasztott középpont és fotópontok között.
- Sugár alapú térbeli keresés.
- Poligonon belüli pontok kiválasztása.
- Tematikus, időbeli és térbeli feltételek együttes használata.

Egy példa összetett keresésre: a felhasználó megjelenítheti azokat a `természet` címkével rendelkező fotókat, amelyek 2026 nyarán készültek, és egy kiválasztott budapesti pont 2 kilométeres környezetében találhatók.

## Kapcsolódó oldalak

- [Mockup](Mockup)
- [Funkcionális követelmények](Funkcionális-követelmények)
- [Nem funkcionális követelmények](Nem-funkcionális-követelmények)
- [Felhasználói történetek](Felhasználói-történetek)
- [Statikus terv](Statikus-terv)
- [Implementációs terv](Implementációs-terv)
- [Tesztelési terv](Tesztelési-terv)
