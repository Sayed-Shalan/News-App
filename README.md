# News-App

An Android news reader that loads headlines from a news API and lets the user share an article.

## Stack

- Kotlin, MVVM with ViewModel and LiveData
- Dagger 2, Retrofit, OkHttp, Kotlin coroutines
- Navigation component with Safe Args, Glide
- Bottom sheet for sharing, collapsing toolbar, Material Design, Facebook SDK for sharing
- Product flavors for dev, staging and production

Application id: `com.sayed.newsapp`.

## Run

Open the project in Android Studio and run the `app` module on a device or emulator. The project dates from 2019 and uses the Android support libraries and Gradle plugin of that time (compileSdk 28, minSdk 18). A current Android Studio will ask to upgrade the Gradle plugin, so you may need an older IDE or a migration to build it.

The news API key is read from the string resource `api_key` in `app/src/main/res/values/strings.xml`. Put your own key there. The repository ships a placeholder (`YOUR_NEWS_API_KEY`), so the app will not load news until you set one.

## Status

Legacy project, kept for reference. It is not actively maintained.
