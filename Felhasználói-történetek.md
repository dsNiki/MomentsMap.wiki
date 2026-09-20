# Felhasználói történetek

A felhasználói történetek a **MomentsMap** alkalmazás funkcionális követelményeit a felhasználó nézőpontjából írják le. Minden történet `AS A – I WANT TO – GIVEN – WHEN – THEN` formátumban tartalmazza a kívánt viselkedést és az elfogadási feltételeket.

A történetek elsődleges szereplője a **Felhasználó**. A funkciók közül a kötelező MVP-funkciók elsődlegesek; a klaszterezés és a poligonalapú keresés magas prioritású, második ütemű funkció.

---

## Fotók hozzáadása

| Funkcionális terület | Sorszám | Elem | Leírás |
|---|---:|---|---|
| Fotók hozzáadása |  | **AS A** | Felhasználó |
|  |  | **I WANT TO** | Fényképet kiválasztani a készülékem galériájából |
|  | 1 | **GIVEN** | A térképes vagy listás főnézetben vagyok |
|  |  | **WHEN** | Megnyomom a kameraikont, majd a `Gallery` gombot |
|  |  | **THEN** | Az alkalmazás megnyitja a készülék galériáját képkiválasztási módban |
|  | 2 | **GIVEN** | A készülék galériája megnyílt |
|  |  | **WHEN** | Kiválasztok egy támogatott fényképfájlt |
|  |  | **THEN** | Az alkalmazás megjeleníti a kiválasztott fénykép előnézetét, és megnyitja a fénykép adatainak szerkesztőfelületét |
|  | 3 | **GIVEN** | A készülék galériája megnyílt |
|  |  | **WHEN** | Megszakítom a képkiválasztást |
|  |  | **THEN** | Az alkalmazás nem hoz létre új fotórekordot, és visszatér a korábbi képernyőre |
|  |  | **I WANT TO** | Új fényképet készíteni az alkalmazáson keresztül |
|  | 1 | **GIVEN** | A térképes vagy listás főnézetben vagyok, és a kamera használata engedélyezett |
|  |  | **WHEN** | Megnyomom a kameraikont, majd a `Camera` gombot |
|  |  | **THEN** | Az alkalmazás megnyitja a készülék kameráját |
|  | 2 | **GIVEN** | A készülék kamerája megnyílt |
|  |  | **WHEN** | Elkészítem és elfogadom a fényképet |
|  |  | **THEN** | Az alkalmazás megjeleníti a fénykép előnézetét, és megnyitja a fénykép adatainak szerkesztőfelületét |
|  | 3 | **GIVEN** | A kamera használatához szükséges engedély még nincs megadva |
|  |  | **WHEN** | A `Camera` gomb megnyomása után elutasítom az engedélykérést |
|  |  | **THEN** | Az alkalmazás jelzi, hogy kameraengedély szükséges, és nem hoz létre új fotórekordot |
|  |  | **I WANT TO** | Lecserélni egy még nem mentett kiválasztott fényképet |
|  | 1 | **GIVEN** | A fénykép adatainak szerkesztőfelületén vagyok, és egy fénykép előnézete látható |
|  |  | **WHEN** | Megnyomom a `Change photo` gombot |
|  |  | **THEN** | Az alkalmazás felajánlja, hogy kamerával új képet készítsek vagy a galériából válasszak másik képet |
|  | 2 | **GIVEN** | Megnyomtam a `Change photo` gombot |
|  |  | **WHEN** | Másik fényképet választok vagy készítek |
|  |  | **THEN** | Az alkalmazás az új fénykép előnézetét és elérhető metaadatait jeleníti meg |

---

## Metaadatok és címkézés

| Funkcionális terület | Sorszám | Elem | Leírás |
|---|---:|---|---|
| Metaadatok és címkézés |  | **AS A** | Felhasználó |
|  |  | **I WANT TO** | Automatikusan kiolvasni a fénykép elérhető EXIF-metaadatait |
|  | 1 | **GIVEN** | Kiválasztottam vagy elkészítettem egy fényképet |
|  |  | **WHEN** | Az alkalmazás feldolgozza a fénykép EXIF-metaadatait |
|  |  | **THEN** | Az alkalmazás kiolvassa és a szerkesztőfelületen megjeleníti az elérhető készítési dátumot és időpontot |
|  | 2 | **GIVEN** | A fénykép EXIF-metaadatai GPS-koordinátát tartalmaznak |
|  |  | **WHEN** | Az alkalmazás feldolgozza a fénykép EXIF-metaadatait |
|  |  | **THEN** | Az alkalmazás automatikusan kitölti a földrajzi szélesség és hosszúság mezőket |
|  | 3 | **GIVEN** | A fénykép EXIF-metaadatai készítési irányt tartalmaznak |
|  |  | **WHEN** | Az alkalmazás feldolgozza a fénykép EXIF-metaadatait |
|  |  | **THEN** | Az alkalmazás eltárolja a készítési irány értékét a fénykép metaadatai között |
|  | 4 | **GIVEN** | A fénykép nem tartalmaz EXIF-metaadatot vagy GPS-koordinátát |
|  |  | **WHEN** | Az alkalmazás befejezi a metaadatok feldolgozását |
|  |  | **THEN** | Az alkalmazás továbbra is lehetővé teszi a fénykép adatainak kézi megadását és mentését |
|  |  | **I WANT TO** | A fénykép készítésének helyét kézzel megadni vagy módosítani |
|  | 1 | **GIVEN** | Egy új vagy már mentett fényképhez nincs GPS-koordináta, vagy módosítani szeretném a korábban tárolt helyet |
|  |  | **WHEN** | Megnyomom a helyadatok módosítására szolgáló vezérlőt |
|  |  | **THEN** | Az alkalmazás térképes helyválasztó módot jelenít meg |
|  | 2 | **GIVEN** | A térkép helyválasztó módban van |
|  |  | **WHEN** | Kijelölök egy pontot a térképen |
|  |  | **THEN** | Az alkalmazás a kiválasztott pont földrajzi szélességi és hosszúsági koordinátáit a fényképhez rendeli |
|  | 3 | **GIVEN** | A térkép helyválasztó módban van |
|  |  | **WHEN** | Megszakítom a hely kiválasztását |
|  |  | **THEN** | Az alkalmazás nem módosítja a fénykép korábban tárolt helyadatait |
|  |  | **I WANT TO** | A fénykép készítési idejét kézzel megadni vagy módosítani |
|  | 1 | **GIVEN** | A fénykép adatainak szerkesztőfelületén vagyok |
|  |  | **WHEN** | Kiválasztok vagy megadok egy dátumot és időpontot |
|  |  | **THEN** | Az alkalmazás a megadott értéket a fénykép készítési idejeként tárolja |
|  | 2 | **GIVEN** | A fénykép adatainak szerkesztőfelületén vagyok |
|  |  | **WHEN** | Érvénytelen dátumot vagy időpontot adok meg |
|  |  | **THEN** | Az alkalmazás jelzi az érvénytelen adatot, és nem engedi a hibás érték mentését |
|  |  | **I WANT TO** | Címet, leírást, kategóriát és címkéket rendelni a fényképhez |
|  | 1 | **GIVEN** | A fénykép adatainak szerkesztőfelületén vagyok |
|  |  | **WHEN** | Címet vagy leírást adok meg |
|  |  | **THEN** | Az alkalmazás a megadott szöveget a fénykép leíró adatai között tárolja mentéskor |
|  | 2 | **GIVEN** | A fénykép adatainak szerkesztőfelületén vagyok |
|  |  | **WHEN** | Kiválasztok egy kategóriát |
|  |  | **THEN** | Az alkalmazás a kiválasztott kategóriát a fényképhez rendeli |
|  | 3 | **GIVEN** | A fénykép adatainak szerkesztőfelületén vagyok |
|  |  | **WHEN** | Egy vagy több, vesszővel elválasztott címkét adok meg |
|  |  | **THEN** | Az alkalmazás külön címkékre bontja és a fényképhez rendeli azokat |
|  | 4 | **GIVEN** | Egy fényképhez már tartozik egy adott címke |
|  |  | **WHEN** | Ugyanazt a címkét ismételten hozzáadom |
|  |  | **THEN** | Az alkalmazás nem hoz létre ismétlődő címkekapcsolatot |

---

## Fotók mentése és kezelése

| Funkcionális terület | Sorszám | Elem | Leírás |
|---|---:|---|---|
| Fotók mentése és kezelése |  | **AS A** | Felhasználó |
|  |  | **I WANT TO** | Elmenteni a fényképet a hozzá tartozó metaadatokkal |
|  | 1 | **GIVEN** | Kiválasztottam vagy elkészítettem egy fényképet, és a fénykép adatainak szerkesztőfelületén vagyok |
|  |  | **WHEN** | Megnyomom a `Save photo` gombot |
|  |  | **THEN** | Az alkalmazás elmenti a fénykép URI-ját és a hozzá tartozó metaadatokat a helyi adatbázisba |
|  | 2 | **GIVEN** | Elmentettem egy fényképet a metaadataival együtt |
|  |  | **WHEN** | Bezárom, majd újra megnyitom az alkalmazást |
|  |  | **THEN** | Az elmentett fénykép és a hozzá tartozó metaadatok továbbra is elérhetők |
|  | 3 | **GIVEN** | A fénykép adatainak szerkesztőfelületén vagyok |
|  |  | **WHEN** | A `Close` vezérlőt választom mentés nélkül |
|  |  | **THEN** | Az alkalmazás megerősítést kér a nem mentett módosítások elvetése előtt |
|  | 4 | **GIVEN** | Mentés közben adatbázis-hiba történik |
|  |  | **WHEN** | Az alkalmazás nem tudja eltárolni a fénykép adatait |
|  |  | **THEN** | Az alkalmazás hibaüzenetet jelenít meg, és nem jelzi sikeresnek a mentést |
|  |  | **I WANT TO** | A mentett fényképeimet listás nézetben böngészni |
|  | 1 | **GIVEN** | Legalább egy fényképet elmentettem az alkalmazásban |
|  |  | **WHEN** | A `List` nézetet választom |
|  |  | **THEN** | Az alkalmazás rácsos elrendezésben jeleníti meg a mentett vagy az aktív szűrésnek megfelelő fényképeket |
|  | 2 | **GIVEN** | Nincs mentett fénykép vagy az aktív szűréshez nincs találat |
|  |  | **WHEN** | A `List` nézetet választom |
|  |  | **THEN** | Az alkalmazás üres állapotot jelenít meg és felajánlja új fénykép hozzáadását vagy a szűrők módosítását |
|  |  | **I WANT TO** | Megnyitni egy mentett fénykép részletes adatlapját |
|  | 1 | **GIVEN** | A listás nézetben legalább egy fénykép látható |
|  |  | **WHEN** | Kiválasztok egy fényképet |
|  |  | **THEN** | Az alkalmazás megjeleníti a fénykép nagyobb előnézetét, leíró adatait, elérhető technikai adatait és térbeli metaadatait |
|  |  | **I WANT TO** | Módosítani egy mentett fénykép metaadatait |
|  | 1 | **GIVEN** | Megnyitottam egy mentett fénykép részletes adatlapját |
|  |  | **WHEN** | Szerkesztési módba lépek, módosítom a címet, leírást, kategóriát, címkéket, időt vagy helyet, majd mentek |
|  |  | **THEN** | Az alkalmazás frissíti a módosított adatokat a helyi adatbázisban |
|  | 2 | **GIVEN** | Egy fénykép koordinátáit módosítom |
|  |  | **WHEN** | A módosítás mentése sikeres |
|  |  | **THEN** | A térképes nézetben a fénykép az új földrajzi helyen jelenik meg |
|  |  | **I WANT TO** | Törölni egy hibásan felvitt vagy már nem szükséges fénykép rekordját |
|  | 1 | **GIVEN** | Megnyitottam egy mentett fénykép részletes adatlapját |
|  |  | **WHEN** | Megnyomom a `Delete` gombot |
|  |  | **THEN** | Az alkalmazás törlési megerősítést kér |
|  | 2 | **GIVEN** | A törlési megerősítő párbeszédablak látható |
|  |  | **WHEN** | Jóváhagyom a törlést |
|  |  | **THEN** | Az alkalmazás törli a fénykép alkalmazásban tárolt rekordját és a kapcsolódó címkekapcsolatokat, de nem törli az eredeti képfájlt a készülék galériájából |
|  | 3 | **GIVEN** | A törlési megerősítő párbeszédablak látható |
|  |  | **WHEN** | Megszakítom a törlést |
|  |  | **THEN** | Az alkalmazás változatlanul megőrzi a fényképet és a hozzá tartozó metaadatokat |

---

## Térképes megjelenítés

| Funkcionális terület | Sorszám | Elem | Leírás |
|---|---:|---|---|
| Térképes megjelenítés |  | **AS A** | Felhasználó |
|  |  | **I WANT TO** | A GPS-koordinátával rendelkező fényképeimet térképen megtekinteni |
|  | 1 | **GIVEN** | Legalább egy mentett fénykép rendelkezik földrajzi koordinátával |
|  |  | **WHEN** | A `Map` nézetet választom |
|  |  | **THEN** | Az alkalmazás a fényképek helyén térképi markereket jelenít meg |
|  | 2 | **GIVEN** | A térképen látható egy fényképet jelölő marker |
|  |  | **WHEN** | Rákoppintok a markerre |
|  |  | **THEN** | Az alkalmazás megjeleníti a fénykép rövid előnézetét és alapvető metaadatait |
|  | 3 | **GIVEN** | Nincs koordinátával rendelkező mentett fénykép |
|  |  | **WHEN** | A `Map` nézetet választom |
|  |  | **THEN** | Az alkalmazás üres állapotot jelenít meg és felajánlja fénykép hozzáadását vagy egy mentett fénykép helyadatának megadását |
|  |  | **I WANT TO** | A fényképeket a térképen átláthatóan böngészni |
|  | 1 | **GIVEN** | A térképes nézet látható |
|  |  | **WHEN** | A térképet húzással mozgatom vagy nagyítom, illetve kicsinyítem |
|  |  | **THEN** | Az alkalmazás a térképet a felhasználói műveletnek megfelelően mozgatja vagy módosítja a nagyítási szintet |
|  |  | **I WANT TO** | Egy fénykép helyére ugrani a részletes adatlapjáról |
|  | 1 | **GIVEN** | Egy koordinátával rendelkező fénykép részletes adatlapján vagyok |
|  |  | **WHEN** | Megnyomom a `Show on map` gombot |
|  |  | **THEN** | Az alkalmazás megnyitja a térképes nézetet, a fénykép koordinátájára pozicionál, és kiemeli a hozzá tartozó markert |
|  |  | **I WANT TO** | A közel azonos helyen készült fényképeket klaszterezve látni |
|  | 1 | **GIVEN** | Az aktuális térképi nézetben több fénykép egymáshoz közel helyezkedik el |
|  |  | **WHEN** | Az alkalmazás megjeleníti a fényképek markereit |
|  |  | **THEN** | A közeli fényképek közös klasztermarkerben jelennek meg |
|  | 2 | **GIVEN** | Egy klasztermarker több fényképet jelöl |
|  |  | **WHEN** | Rákoppintok a klasztermarkerre vagy ránagyítok a térképre |
|  |  | **THEN** | Az alkalmazás kisebb klasztereket vagy egyedi fényképmarkereket jelenít meg |
|  | 3 | **GIVEN** | Egy klasztermarker látható a térképen |
|  |  | **WHEN** | Megtekintem a klasztermarkert |
|  |  | **THEN** | A marker jelzi a klaszterhez tartozó fényképek számát |

---

## Keresés és szűrés

| Funkcionális terület | Sorszám | Elem | Leírás |
|---|---:|---|---|
| Keresés és szűrés |  | **AS A** | Felhasználó |
|  |  | **I WANT TO** | Szöveges keresést indítani a fényképeim között |
|  | 1 | **GIVEN** | A térképes vagy listás főnézetben vagyok |
|  |  | **WHEN** | Szöveget írok a keresőmezőbe |
|  |  | **THEN** | Az alkalmazás a megadott szöveg alapján szűri a fényképeket cím és címke szerint |
|  | 2 | **GIVEN** | Van aktív szöveges keresési feltétel |
|  |  | **WHEN** | Törlöm a keresőmező tartalmát |
|  |  | **THEN** | Az alkalmazás megszünteti a szöveges keresési feltételt, és az egyéb aktív szűrőknek megfelelő fényképeket jeleníti meg |
|  |  | **I WANT TO** | Címke vagy kategória alapján keresni a fényképeim között |
|  | 1 | **GIVEN** | Mentettem címkével vagy kategóriával rendelkező fényképeket |
|  |  | **WHEN** | A szűrőpanelen kiválasztok egy vagy több címkét, illetve kategóriát |
|  |  | **THEN** | Az alkalmazás csak a kiválasztott feltételeknek megfelelő fényképeket jeleníti meg |
|  | 2 | **GIVEN** | A kiválasztott címkéhez vagy kategóriához nem tartozik fénykép |
|  |  | **WHEN** | A szűrés lefut |
|  |  | **THEN** | Az alkalmazás üres találati állapotot jelenít meg |
|  |  | **I WANT TO** | Időintervallum alapján keresni a fényképeim között |
|  | 1 | **GIVEN** | A szűrőpanel meg van nyitva |
|  |  | **WHEN** | Megadok egy kezdő és egy záró dátumot |
|  |  | **THEN** | Az alkalmazás csak a megadott időintervallumban készült fényképeket jeleníti meg |
|  | 2 | **GIVEN** | A szűrőpanel meg van nyitva |
|  |  | **WHEN** | A kezdő dátumot későbbre állítom, mint a záró dátumot |
|  |  | **THEN** | Az alkalmazás jelzi az érvénytelen dátumtartományt és nem indítja el a szűrést |
|  |  | **I WANT TO** | Egy középpont és egy sugár alapján térbeli keresést indítani |
|  | 1 | **GIVEN** | A szűrőpanel meg van nyitva |
|  |  | **WHEN** | Bekapcsolom a sugár alapú keresést, kijelölök egy középpontot, és pozitív sugarat adok meg |
|  |  | **THEN** | Az alkalmazás térbeli keresést indít a megadott körön belül |
|  | 2 | **GIVEN** | Megadtam egy középpontot és egy `r` méteres sugarat |
|  |  | **WHEN** | Egy fénykép helye legfeljebb `r` méterre található a középponttól |
|  |  | **THEN** | A fénykép szerepel a találati listában és a térképen |
|  | 3 | **GIVEN** | Megadtam egy középpontot és egy `r` méteres sugarat |
|  |  | **WHEN** | Egy fénykép helye `r` méternél távolabb található a középponttól |
|  |  | **THEN** | A fénykép nem szerepel a találatok között |
|  | 4 | **GIVEN** | Sugár alapú térbeli keresést szeretnék indítani |
|  |  | **WHEN** | Nem adok meg középpontot, vagy nulla, illetve negatív sugarat adok meg |
|  |  | **THEN** | Az alkalmazás jelzi az érvénytelen keresési feltételt és nem indít keresést |
|  |  | **I WANT TO** | Törölni az összes aktív szűrőfeltételt |
|  | 1 | **GIVEN** | Legalább egy címke-, kategória-, dátum- vagy térbeli szűrő aktív |
|  |  | **WHEN** | Megnyomom a `Reset` gombot |
|  |  | **THEN** | Az alkalmazás törli az összes aktív szűrőfeltételt és ismét az összes mentett fényképet jeleníti meg |
|  |  | **I WANT TO** | Egy általam kijelölt területen belül keresni |
|  | 1 | **GIVEN** | A térképes területkijelölési módban vagyok |
|  |  | **WHEN** | Legalább három ponttal zárt poligont rajzolok |
|  |  | **THEN** | Az alkalmazás megjeleníti a kijelölt területet és lehetővé teszi a keresés indítását |
|  | 2 | **GIVEN** | Érvényes zárt poligont jelöltem ki |
|  |  | **WHEN** | Elindítom a keresést |
|  |  | **THEN** | Az alkalmazás csak a kijelölt poligonon belül elhelyezkedő koordinátával rendelkező fényképeket jeleníti meg |
|  | 3 | **GIVEN** | Térképes területkijelölési módban vagyok |
|  |  | **WHEN** | Háromnál kevesebb pontot jelölök ki |
|  |  | **THEN** | Az alkalmazás jelzi, hogy a terület kijelöléséhez legalább három pont szükséges, és nem indít keresést |

---

## Opcionális bővítések

| Funkcionális terület | Sorszám | Elem | Leírás |
|---|---:|---|---|
| Opcionális bővítések |  | **AS A** | Felhasználó |
|  |  | **I WANT TO** | Exportálni egy fénykép metaadatait |
|  | 1 | **GIVEN** | Egy mentett fénykép részletes adatlapján vagyok |
|  |  | **WHEN** | Megnyomom az `Export` gombot és kiválasztom a támogatott exportformátumot |
|  |  | **THEN** | Az alkalmazás létrehozza a fényképhez tartozó elérhető metaadatok exportját |
|  |  | **I WANT TO** | Ember által olvasható helynevet látni a koordináták mellett |
|  | 1 | **GIVEN** | Egy fénykép rendelkezik GPS-koordinátával |
|  |  | **WHEN** | Az alkalmazás sikeresen visszageokódolja a koordinátákat |
|  |  | **THEN** | Az alkalmazás a koordináták mellett megjeleníti az elérhető település- vagy helynevet |
|  |  | **I WANT TO** | A készítési irányt térképen is megjeleníteni |
|  | 1 | **GIVEN** | Egy fénykép rendelkezik készítési irány metaadattal |
|  |  | **WHEN** | Megnyitom a fénykép helyét a térképen |
|  |  | **THEN** | Az alkalmazás a marker mellett a készítési irányt jelző orientációs elemet jelenít meg |
