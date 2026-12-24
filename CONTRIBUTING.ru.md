# Как помочь проекту

[English](CONTRIBUTING.md) · **Русский**

Как добавить источник или починить сломанный.

## Что нужно

- [Kotlin](https://kotlinlang.org/) и основы разбора сайтов: [jsoup](https://jsoup.org/) или JSON API.
- JDK 17 и [IntelliJ IDEA](https://www.jetbrains.com/idea/) или [Android Studio](https://developer.android.com/studio).

Устройство с Android не нужно: парсеры пишутся и проверяются прямо в этом проекте. Для последней проверки можно взять приложение Hanten.

## Где что лежит

Всё находится в `src/main/kotlin/hanten/wre/app/parsers/`.

| Путь | Что там |
|---|---|
| `MangaParser.kt` | API парсера. Все его члены описаны |
| `core` | Базовые классы с разбивкой на страницы и без неё |
| `site/<язык>` | Парсеры отдельных сайтов |
| `site/<движок>` | Общие классы для сайтов на одном движке, например `madara` |
| `site/novel` | Источники ранобэ |
| `util` | Расширения для jsoup, JSON и корутин |

![Схема классов парсеров](docs/parser_classes.png)

## Напишите парсер

1. **Изучите сайт.** Сначала поищите API. Если документации нет, [посмотрите сетевые запросы](https://firefox-source-docs.mozilla.org/devtools-user/) в браузере.
2. **Выберите базовый класс.**

| Сайт | Базовый класс |
|---|---|
| Работает на известном движке | Класс этого движка, например `MadaraParser` |
| Делит список на страницы | `PagedMangaParser` |
| Показывает всё на одной странице | `SinglePageMangaParser` |
| Использует смещение | `AbstractMangaParser` |

3. **Создайте класс.** У него один параметр конструктора, `MangaLoaderContext`, и аннотация `MangaSourceParser` с именем, названием и языком источника.
4. **Посмотрите похожие парсеры:**

| Подход | Пример |
|---|---|
| JSON API | [DesuMeParser](src/main/kotlin/hanten/wre/app/parsers/site/ru/DesuMeParser.kt) |
| GraphQL | [AnibelParser](src/main/kotlin/hanten/wre/app/parsers/site/be/AnibelParser.kt) |
| HTML | [MangaTownParser](src/main/kotlin/hanten/wre/app/parsers/site/en/MangaTownParser.kt) |

## Правила

- **Не пишите домен в коде.** Укажите основной в `configKeyDomain` и используйте `domain`.
- **ID должны быть уникальными и не зависеть от домена.** Используйте `generateUid` с относительным URL или ID самого сайта. Иначе читатели потеряют историю, когда сайт переедет.
- **`availableSortOrders` не должен быть пустым.** Если на сайте нет сортировки, укажите самое подходящее значение.
- **Берите расширения из `util`** вместо обычных функций jsoup: они лучше работают с `null` и дают понятные ошибки.
- **Если прямой ссылки на картинку нет,** положите промежуточный URL в `Page.url`, а прямой получите в `getPageUrl`.
- **Проверяйте необязательные поля через `assert`,** например `assert(author != null)`. На пользователей это не влияет, но помогает найти ошибки в тестах.
- **Чтобы изменить запросы и ответы,** переопределите `intercept`. Он работает и для картинок.

## Проверьте

1. В [`MangaSources.kt`](src/test/kotlin/hanten/wre/app/parsers/MangaSources.kt) добавьте имя своего источника в `names`. Это изменение не отправляйте в репозиторий.
2. Запустите тест. Он работает с настоящим сайтом:

```bash
./gradlew test --tests "hanten.wre.app.parsers.MangaParserTest"
```

3. Если нужен удобный отчёт в HTML, запустите `./gradlew generateTestsReport`.

[`RuUaRevisionTest`](src/test/kotlin/hanten/wre/app/parsers/site/revision/RuUaRevisionTest.kt) проверяет сразу русские и украинские источники.

## Pull request

Откройте pull request в `master` и напишите, какой источник вы добавили или починили. CI соберёт проект и запустит тесты, которым не нужна сеть. Проверка на живых сайтах запускается вручную, потому что часть из них блокирует серверы CI.

Сборка обновляет в `.github/summary.yaml` число источников. Отправляйте этот файл, только если добавили или убрали источник.

Если меняете документ, измените и его копию на другом языке.

## Вопросы

Откройте [issue](https://github.com/DezFix/hanten-parsers/issues). Проблемы самого приложения отправляйте в [репозиторий Hanten](https://github.com/DezFix/Hanten/issues).
