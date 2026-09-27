## Technológiai stack

| Réteg | Technológia |
|---|---|
| Keretrendszer | React Native (Expo managed workflow) |
| Nyelv | JavaScript |
| Navigáció | Expo Router / React Navigation |
| Térkép | react-native-maps |
| Helyi adatbázis | SQLite (expo-sqlite) |
| EXIF-olvasás | expo-image-picker + expo-media-library |
| Kamera / galéria | expo-camera, expo-image-picker |
| Állapotkezelés | React Context API + useReducer |
| Tesztelés | Jest |
| Kódminőség | ESLint, Prettier |
| Verziókövetés | Git + GitHub |

---

## Rétegarchitektúra

Az alkalmazás három fő rétegre tagolódik: megjelenítési réteg, üzleti logika réteg és adatréteg. A rétegek kizárólag a szomszédos réteggel kommunikálnak.

```
┌──────────────────────────────────────────────────────────────────┐
│                       Megjelenítési réteg                        │
│                                                                  │
│  React Native – natív UI komponensek                             │
│  Expo Router – fájlalapú navigáció, képernyők közötti váltás     │
│  react-native-maps – interaktív térkép, markerek, klaszterek     │
│  React Context API + useReducer – globális UI állapotkezelés     │
├──────────────────────────────────────────────────────────────────┤
│                      Üzleti logika réteg                         │
│                                                                  │
│  JavaScript szolgáltatásmodulok (services/)                      │
│  expo-image-picker – kamera és galéria hozzáférés                │
│  expo-media-library – EXIF-metaadatok kiolvasása                 │
│  Haversine-képlet – sugár alapú távolságszámítás                 │
│  Pont–poligon algoritmus – területalapú térbeli szűrés           │
├──────────────────────────────────────────────────────────────────┤
│                          Adatréteg                               │
│                                                                  │
│  expo-sqlite – helyi SQLite adatbázis                            │
│  Repository modulok (db/) – CRUD műveletek, lekérdezések         │
│  4 tábla: photos, categories, tags, photo_tags                   │
└──────────────────────────────────────────────────────────────────┘
```

## Képernyők és navigáció

Az alkalmazás egyetlen navigációs veremre épül. A főképernyő a térkép/lista nézetváltót tartalmazza, amelyből minden más képernyő elérhető.

```
MainScreen (Tab: Map / List)
├── MapScreen
│   └── PhotoMarker (egyedi marker)
│   └── ClusterMarker (klaszter marker)
├── ListScreen
│   └── PhotoGridItem (rácsos listaelem)
├── PhotoDetailScreen
│   └── TagList
│   └── MapPreview
├── AddPhotoScreen
│   └── PhotoPreview
│   └── MetadataForm
│       ├── DateTimePicker
│       ├── LocationPicker (térképes helyválasztó)
│       ├── CategoryPicker
│       └── TagInput
└── FilterPanel (modális / alsó lap)
    ├── TagFilter
    ├── CategoryFilter
    ├── DateRangeFilter
    └── RadiusFilter / PolygonFilter
```

---

## Mappastruktúra

```
momentsmap/
├── app/                        # Expo Router képernyők
│   ├── index.jsx               # Belépési pont → MainScreen
│   ├── map.jsx                 # MapScreen
│   ├── list.jsx                # ListScreen
│   ├── photo/
│   │   ├── [id].jsx            # PhotoDetailScreen
│   │   └── add.jsx             # AddPhotoScreen
│   └── _layout.jsx             # Navigációs elrendezés
├── components/                 # Újrafelhasználható UI komponensek
│   ├── PhotoGridItem.jsx
│   ├── PhotoMarker.jsx
│   ├── ClusterMarker.jsx
│   ├── MetadataForm.jsx
│   ├── LocationPicker.jsx
│   ├── DateTimePicker.jsx
│   ├── TagInput.jsx
│   ├── ConfirmDialog.jsx
│   └── EmptyState.jsx
├── services/                   # Üzleti logika
│   ├── photoService.js
│   ├── exifService.js
│   ├── filterService.js
│   ├── geoService.js
│   ├── clusterService.js
│   └── exportService.js
├── db/                         # Adatréteg
│   ├── database.js
│   ├── photoRepository.js
│   ├── tagRepository.js
│   └── categoryRepository.js
├── context/                    # Állapotkezelés
│   ├── PhotoContext.jsx
│   └── FilterContext.jsx
├── hooks/                      # Egyedi React hookok
│   ├── usePhotos.js
│   ├── useFilters.js
│   └── useLocation.js
├── utils/                      # Kisebb segédfüggvények
│   └── formatDate.js
├── constants/                  # Állandók, pl. kategóriák listája
│   └── categories.js
├── __tests__/                  # Egységtesztek
│   ├── geoService.test.js
│   ├── filterService.test.js
│   └── exifService.test.js
└── assets/                     # Képek, ikonok
```

---

## Komponensek közötti adatfolyam

Az alábbi folyamat egy új fénykép mentésének teljes útját mutatja be a rétegeken keresztül:

```
[AddPhotoScreen]
   │  URI + kitöltött MetadataForm adatok
   ▼
[photoService.js]
   │  exifService.js → EXIF kiolvasás
   │  geoService.js → koordináta validálás
   ▼
[photoRepository.js]
   │  INSERT INTO photos ...
   ▼
[database.js – SQLite]
   │  sikeres mentés
   ▼
[PhotoContext – dispatch UPDATE_PHOTOS]
   │  új állapot
   ▼
[MapScreen + ListScreen újrarenderelés]
```

---

## Osztálydiagram

### Adatmodellek

A `Photo`, `Tag` és `Category` osztályok az SQLite-adatbázis tábláinak JavaScript oldali reprezentációi. Ezek egyszerű adatobjektumok, logika nélkül – az üzleti logika réteg szolgáltatásai dolgoznak velük.

- `Photo` és `Category` között 0..\* – 0..1 kapcsolat áll fenn: egy fotóhoz legfeljebb egy kategória rendelhető.
- `Photo` és `Tag` között 0..\* – 0..\* kapcsolat áll fenn: egy fotóhoz több tag is tartozhat, és egy tag több fotóhoz is.

### Adatréteg

A repository osztályok (`PhotoRepository`, `TagRepository`, `CategoryRepository`) az SQLite-adatbázis fölé húzott absztrakciós réteg. Minden CRUD-művelet `Promise`-t ad vissza, így az üzleti logika aszinkron módon hívja őket. Mindhárom a `Database` osztályon keresztül ér el az adatbázis-kapcsolathoz.

### Üzleti logika réteg

- `PhotoService` – a fotókezelés belépési pontja: koordinálja az EXIF-olvasást (`ExifService`), a koordinátavalidálást (`GeoService`) és az adatbázisba mentést (`PhotoRepository`).
- `FilterService` – szöveges, kategória és dátumszűrést végez; térbeli szűréshez a `GeoService`-t hívja.
- `GeoService` – a két térbeli algoritmus helye: Haversine-távolság (sugár alapú szűrés) és pont–poligon ellenőrzés (területalapú szűrés). Ezek az egységtesztekkel lefedendő függvények.
- `ClusterService` – a markereket előkészíti a térkép számára.
- `ExportService` – opcionális metaadat-export JSON és CSV formátumban.

### Kontextusok

A `PhotoContext` és `FilterContext` a React állapotkezelési réteg osztályai. Nem közvetlenül az adatbázist hívják, hanem a szolgáltatásrétegen keresztül dolgoznak.

```mermaid
classDiagram
    direction TB

    class Photo {
        +int id
        +string uri
        +string title
        +string description
        +string created_at
        +float latitude
        +float longitude
        +float bearing
        +int width
        +int height
        +float aperture
        +string shutter_speed
        +int iso
        +int category_id
        +string added_at
        +Tag[] tags
    }

    class Tag {
        +int id
        +string name
    }

    class Category {
        +int id
        +string name
    }

    Photo "0..*" --> "0..1" Category : category_id
    Photo "0..*" --> "0..*" Tag : photo_tags

    class PhotoRepository {
        +insertPhoto(photo) Promise~int~
        +getAllPhotos() Promise~Photo[]~
        +getPhotoById(id) Promise~Photo~
        +updatePhoto(id, data) Promise~void~
        +deletePhoto(id) Promise~void~
    }

    class TagRepository {
        +insertTagIfNotExists(name) Promise~int~
        +getTagsForPhoto(photoId) Promise~Tag[]~
        +addTagToPhoto(photoId, tagId) Promise~void~
        +removeTagFromPhoto(photoId, tagId) Promise~void~
    }

    class CategoryRepository {
        +getAllCategories() Promise~Category[]~
        +seedCategories() Promise~void~
    }

    class Database {
        +initDatabase() Promise~void~
        +getConnection() SQLiteDatabase
    }

    PhotoRepository --> Database : használ
    TagRepository --> Database : használ
    CategoryRepository --> Database : használ
    PhotoRepository ..> Photo : visszaad
    TagRepository ..> Tag : visszaad
    CategoryRepository ..> Category : visszaad

    class PhotoService {
        +savePhoto(uri, metadata) Promise~Photo~
        +getPhotos() Promise~Photo[]~
        +updatePhoto(id, data) Promise~void~
        +deletePhoto(id) Promise~void~
    }

    class ExifService {
        +readExif(uri) Promise~ExifData~
    }

    class FilterService {
        +applyFilters(photos, filters) Photo[]
        +filterByText(photos, query) Photo[]
        +filterByCategory(photos, categoryId) Photo[]
        +filterByDateRange(photos, from, to) Photo[]
    }

    class GeoService {
        +filterByRadius(photos, center, radiusM) Photo[]
        +filterByPolygon(photos, points) Photo[]
        +haversineDistance(coord1, coord2) float
        +isPointInPolygon(point, polygon) bool
    }

    class ClusterService {
        +prepareMarkers(photos) MarkerData[]
    }

    class ExportService {
        +exportToJson(photo) string
        +exportToCsv(photo) string
    }

    PhotoService --> PhotoRepository : használ
    PhotoService --> TagRepository : használ
    PhotoService --> ExifService : használ
    PhotoService --> GeoService : használ
    FilterService --> GeoService : használ
    PhotoService ..> Photo : visszaad

    class PhotoContext {
        +Photo[] photos
        +string searchQuery
        +dispatch(action) void
        +loadPhotos() void
    }

    class FilterContext {
        +string[] selectedTags
        +int categoryId
        +string dateFrom
        +string dateTo
        +Coordinate center
        +float radiusKm
        +Coordinate[] polygonPoints
        +dispatch(action) void
        +reset() void
    }

    PhotoContext --> PhotoService : használ
    PhotoContext --> FilterService : használ
    FilterContext --> GeoService : használ
```

---
