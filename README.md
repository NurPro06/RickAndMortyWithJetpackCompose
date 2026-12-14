# Rick and Morty — Jetpack Compose

An Android app that browses the [Rick and Morty API](https://rickandmortyapi.com): characters, episodes and locations, each with a detail screen, plus a list of favorite characters saved on the device.

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=flat&logo=jetpackcompose&logoColor=white)
![Paging 3](https://img.shields.io/badge/Paging%203-30363D?style=flat)
![Retrofit](https://img.shields.io/badge/Retrofit-30363D?style=flat)
![Room](https://img.shields.io/badge/Room-30363D?style=flat)
![Koin](https://img.shields.io/badge/Koin-30363D?style=flat)

## Features

- **Four tabs** with a bottom navigation bar: Characters, Locations, Episodes, Favorites
- **Endless lists** — characters, episodes and locations load page by page with Paging 3
- **Detail screens** for a character, an episode and a location
- **Favorites** — save characters to a local Room database and see them offline
- **Pull to refresh** on the lists
- Images loaded with Coil

## Architecture

MVVM with a repository layer and dependency injection through Koin.

```
app/src/main/java/kg/geeks/rickandmortywithjetpackcompose/
├── data/
│   ├── api/           Retrofit services: characters, episodes, locations
│   ├── dto/           API response models
│   ├── local/         Room database and DAO for favorite characters
│   ├── repository/    CharacterRepository, EpisodeRepository, LocationRepository
│   └── modules/       Koin data module (Retrofit, OkHttp, Room)
└── ui/
    ├── navigation/    Bottom navigation and the nav graph
    ├── screens/       character · episode · location · favorite
    │                  each with a ViewModel, a PagingSource and a detail screen
    ├── module/        Koin UI module (ViewModels)
    └── theme/
```

## Tech stack

| Layer | Libraries |
|---|---|
| UI | Jetpack Compose, Material, Navigation Compose, Coil, Accompanist SwipeRefresh |
| State | ViewModel, Kotlin coroutines, Paging 3 (`paging-compose`) |
| Network | Retrofit, Gson converter, OkHttp logging interceptor |
| Storage | Room |
| DI | Koin |

`compileSdk 35` · `minSdk 28`

## Run it

1. Clone the repo and open it in Android Studio.
2. Let Gradle sync.
3. Run the `app` configuration on an emulator or a device (Android 9+).

No API key is needed — the Rick and Morty API is public.
