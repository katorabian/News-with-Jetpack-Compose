# Compose News

Мультимодульный Android-проект из пяти самостоятельных приложений. В одном репозитории собраны production-like клиент ленты, кастомная графика, жесты, анимации и современная presentation-архитектура на Kotlin и Jetpack Compose.

<p align="center">
  <img src="docs/media/compose-news-login.png" width="220" alt="Compose News login" />
  <img src="docs/media/terminal-chart.png" width="220" alt="Terminal candlestick chart" />
  <img src="docs/media/mvi-contacts.png" width="220" alt="MVI contacts list" />
</p>

## Что внутри

| Модуль | Приложение | Фокус |
| --- | --- | --- |
| `:app` | Compose News | Clean Architecture, VK OAuth, лента, лайки, комментарии |
| `:terminal` | Terminal | Кастомный candlestick-график на Canvas, pinch/pan, Retrofit |
| `:mvidecomposetest` | MviDecomposeTest | Decompose navigation + MVIKotlin stores |
| `:custom_view` | CustomView | Рисование на Canvas и drag-жесты |
| `:practice` | Practice | Compose-анимации, swipe-карточки, Flow |

Стек общий для репозитория: Kotlin 1.9, AGP 8.5, Gradle 8.7, Compose BOM 2024.08, minSdk 24, compile/target SDK 34.

## Compose News

Клиент рекомендованной ленты VK. После авторизации открывается home-граф с нижней навигацией, бесконечной лентой, лайками, комментариями и swipe-to-dismiss поста.

<p align="center">
  <img src="docs/media/compose-news-login.png" width="260" alt="Экран входа Compose News" />
</p>

Архитектура разложена по слоям:

- **presentation** — Compose-экраны, ViewModel, Navigation Compose, кастомный `ViewModelFactory`
- **domain** — модели, use case, контракты репозиториев
- **data** — Retrofit/Gson, мапперы DTO → domain, VK SDK storage
- **di** — Dagger 2 + KSP, `@ApplicationScope`, multibinding ViewModel

Лента грузит `newsfeed.getRecommended` с пагинацией через `start_from`. Пост можно лайкнуть (`likes.add` / `likes.delete`), скрыть свайпом (`newsfeed.ignoreItem`) и открыть комментарии (`wall.getComments`). Картинки тянет Coil, сеть логирует OkHttp interceptor.

Скриншоты живой ленты в README не включены: текущий OAuth VK отвечает `Security Error`, а `newsfeed.getRecommended` больше не отдаёт данные. Экран входа, навигация и слои клиента остаются в репозитории как законченный Compose/Clean Architecture кейс.

## Terminal

Биржевой терминал с собственным candlestick-графиком. Бары AAPL приходят из Polygon aggregates API, таймфреймы переключаются чипами M5 / M15 / M30 / H1.

<p align="center">
  <img src="docs/media/terminal-chart.png" width="260" alt="График Terminal" />
  <img src="docs/media/terminal.gif" width="260" alt="Жесты графика Terminal" />
</p>

График целиком рисуется на Compose `Canvas`: свечи, сетка, пунктирные уровни цены и подписи осей. Масштаб и панорама сделаны через `transformable` — pinch меняет ширину бара, drag двигает видимое окно. Состояние экрана живёт в `TerminalViewModel` и `StateFlow`. Ключ API читается из `gradle.properties` и попадает в `BuildConfig`.

## MVI Decompose Contacts

Контакты на Decompose и MVIKotlin. Корневой компонент держит стек `ContactList → AddContact / EditContact`, системная кнопка назад обрабатывается через `handleBackButton`.

<p align="center">
  <img src="docs/media/mvi-contacts.png" width="220" alt="Список контактов" />
  <img src="docs/media/mvi-add-contact.png" width="220" alt="Форма нового контакта" />
  <img src="docs/media/mvi.gif" width="220" alt="Добавление контакта" />
</p>

Каждый экран — отдельный Store: `Intent`, `State`, `Label`. Список подписан на `Flow` репозитория, сохранение контакта публикует label и возвращает на предыдущий экран. Domain слой тонкий: use case поверх `Repository`, in-memory реализация в data.

## Custom View

Полноэкранный холст на Compose `Canvas`. Drag собирает точки в `Path`, линия рисуется градиентом Cyan → Magenta и обводкой 10.dp.

<p align="center">
  <img src="docs/media/custom-view-draw.png" width="260" alt="Рисунок на Canvas" />
  <img src="docs/media/custom-view.gif" width="260" alt="Рисование жестом" />
</p>

Жест обрабатывается `detectDragGestures`: старт штриха помечается отдельной точкой, движение дописывает historical positions. Состояние холста сохраняется через `rememberSaveable`.

## Practice

Песочница Compose UI: анимации, жесты и учебные Flow-экраны.

<p align="center">
  <img src="docs/media/practice-animations.gif" width="240" alt="AnimatedContent между экранами" />
  <img src="docs/media/practice-instagram.png" width="240" alt="Instagram-like карточки" />
  <img src="docs/media/instagram.gif" width="240" alt="Follow и swipe-to-dismiss" />
</p>

`AnimateContent` переключает экраны через `AnimatedContent` и горизонтальный slide на 2 секунды. Instagram-like лента показывает карточки профиля, Follow/Unfollow и `SwipeToDismissBox` с порогом в половину ширины экрана. Рядом лежат упражнения на Kotlin Flow и связку View/Compose.

Чтобы открыть Instagram-экран, в `PracticeActivity` достаточно показать `InstagramScreen` вместо `AnimateContent`.

## Технологии

- **UI:** Jetpack Compose, Material 3, Navigation Compose, Coil, Canvas, gestures, animation APIs
- **Presentation:** ViewModel, StateFlow, LiveData, Decompose, MVIKotlin
- **DI:** Dagger 2, KSP
- **Network:** Retrofit, Gson, OkHttp logging, VK Android SDK 4.1.0
- **Async:** Kotlin Coroutines, Flow
- **Build:** Gradle Kotlin DSL, version catalog, BuildConfig

## Запуск

Нужны Android Studio с JDK 17+ и устройство или эмулятор с API 24+.

```bash
./gradlew :app:installDebug
./gradlew :terminal:installDebug
./gradlew :mvidecomposetest:installDebug
./gradlew :custom_view:installDebug
./gradlew :practice:installDebug
```

Для Terminal добавьте ключ Polygon в `gradle.properties`:

```properties
apiKey="YOUR_POLYGON_API_KEY"
```

Compose News ходит в VK API и требует рабочую авторизацию приложения. Terminal без ключа не соберётся: Gradle явно проверяет наличие `apiKey`.