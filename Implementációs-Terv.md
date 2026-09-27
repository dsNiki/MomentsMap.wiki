# Implementációs terv

## Programozási nyelv

**JavaScript (ES2022+)**

Az alkalmazás teljes forráskódja JavaScript nyelven készül. 
---

## Fejlesztői környezet és platform

### Expo managed workflow

Az alkalmazás **Expo managed workflow** keretében készül. Ez azt jelenti, hogy a natív Android projekt fájlokat (pl. `android/` mappák) az Expo kezeli, nem kell közvetlenül módosítani őket.

Előnyei a projekthez képest:
- Gyors indulás, nincs szükség Android Studio telepítésre a fejlesztés során.
- Az Expo Go alkalmazáson keresztül valós Android készüléken tesztelhető a fejlesztés közben.
- Az Expo SDK csomagjai (kamera, galéria, SQLite, EXIF) egységesen kezeltek, kompatibilitási problémák nélkül.

### Célplatform

Az alkalmazás elsődleges célplatformja **Android**. iOS-on való futtatás nem követelmény (NFK-04).

### Fejlesztői eszközök

| Eszköz | Cél |
|---|---|
| Node.js (LTS) | JavaScript futtatókörnyezet, csomagkezelő alap |
| npm | Csomagkezelő |
| Expo CLI | Projekt indítása, build, Expo Go kapcsolat |
| Expo Go (Android) | Valós eszközön való tesztelés fejlesztés közben |
| VS Code | Kódszerkesztő |
| Git + GitHub | Verziókövetés, feladatkövetés (Issues) |

---

## Könyvtárak és indoklásuk

### Alap keretrendszer

| Csomag | Verzió | Indoklás |
|---|---|---|
| `expo` | ~51 | Managed workflow platform, SDK csomagok egységes kezelése |
| `react-native` | 0.74 | Natív mobilUI alap, Android és iOS komponensek |
| `react` | 18 | Komponensalapú UI, Context API, hookok |

### Navigáció

| Csomag | Verzió | Indoklás |
|---|---|---|
| `expo-router` | ~3 | Fájlalapú navigáció – az `app/` mappa struktúrája közvetlenül meghatározza az útvonalakat, kevesebb konfigurációt igényel mint a hagyományos React Navigation |

### Helyi adatbázis

| Csomag | Verzió | Indoklás |
|---|---|---|
| `expo-sqlite` | ~13 | Helyi SQLite adatbázis – az alkalmazás internetkapcsolat nélkül is működik, a metaadatok eszközön maradnak (NFK-15, NFK-16). Az Expo SDK-val kompatibilis, managed workflow-ban közvetlen natív konfiguráció nélkül használható. |

### Kamera, galéria és EXIF

| Csomag | Verzió | Indoklás |
|---|---|---|
| `expo-image-picker` | ~15 | Kamera és galéria hozzáférés egységes API-n keresztül. Kezeli az Android engedélykéréseket (NFK-17, NFK-18). |
| `expo-media-library` | ~16 | EXIF-metaadatok kiolvasása a kiválasztott fényképből (FK-06–FK-09). |

### Térkép

| Csomag | Verzió | Indoklás |
|---|---|---|
| `react-native-maps` | ~1.10 | A React Native ökoszisztéma legelterjedtebb térképes csomagja. Androidon Google Maps motort használ. Biztosítja a `MapView`, `Marker`, `Circle` és `Polygon` komponenseket, amelyek a térképes megjelenítés, sugár alapú és poligon alapú szűrés vizuális részéhez szükségesek (FK-28–FK-34, FK-40–FK-47). |
| `react-native-map-clustering` | ~1.1 | A `react-native-maps` önmagában nem klaszterez. Ez a csomag egy lecserélt `MapView`-t biztosít, amely automatikusan összevonja a közel lévő markereket és számot jelenít meg rajtuk (FK-32–FK-34). |

### Tesztelés

| Csomag | Verzió | Indoklás |
|---|---|---|
| `jest` | ~29 | A React Native és Expo ökoszisztéma alapértelmezett tesztelési keretrendszere. Az üzleti logika réteg (`geoService.js`, `filterService.js`, `exifService.js`) egységtesztjei ezzel futnak (NFK-35–NFK-40). |
| `jest-expo` | ~51 | Az Expo projektekhez előkonfigurált Jest preset, amely kezeli a natív modulok mockolását. |

### Kódminőség

| Csomag | Verzió | Indoklás |
|---|---|---|
| `eslint` | ~8 | Statikus kódelemzés, hibák és stílusproblémák jelzése (NFK-32). |
| `eslint-config-expo` | – | Az Expo projektekhez ajánlott ESLint szabálykészlet. |
| `prettier` | ~3 | Automatikus kódformázás, egységes stílus az egész projektben (NFK-32). |

---

## Fejlesztési és build folyamat

```
Fejlesztés közbeni tesztelés:
  npx expo start → Expo Go (Android készülék) → élő újratöltés

Egységtesztek futtatása:
  npx jest --runInBand

Linting és formázás:
  npx eslint .
  npx prettier --write .

Production build (ha szükséges):
  eas build --platform android
```

---

## Könyvtárak közötti függőségi rend

Az alábbi ábra megmutatja, hogy az egyes könyvtárak melyik rétegben helyezkednek el és milyen funkciókhoz kapcsolódnak:

```
┌──────────────────────────────────────────────────────────────┐
│                     Megjelenítési réteg                      │
│  react-native, expo-router, react-native-maps,               │
│  react-native-map-clustering, React Context API              │
├──────────────────────────────────────────────────────────────┤
│                    Üzleti logika réteg                       │
│  expo-image-picker, expo-media-library,                      │
│  egyedi JS modulok (geoService, filterService, exifService)  │
├──────────────────────────────────────────────────────────────┤
│                        Adatréteg                             │
│  expo-sqlite, egyedi repository modulok                      │
└──────────────────────────────────────────────────────────────┘

Fejlesztői eszközök (nem kerülnek a production buildbe):
  jest, jest-expo, eslint, eslint-config-expo, prettier
```
