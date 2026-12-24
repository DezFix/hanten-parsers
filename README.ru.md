<div align="center">

<img src="https://raw.githubusercontent.com/DezFix/Hanten/devel/metadata/en-US/icon.png" width="120" alt="Логотип Hanten">

# Hanten parsers

**Библиотека источников манги и ранобэ для JVM и Android**

[![JitPack](https://jitpack.io/v/DezFix/hanten-parsers.svg)](https://jitpack.io/#DezFix/hanten-parsers)
[![Лицензия](https://img.shields.io/badge/%D0%BB%D0%B8%D1%86%D0%B5%D0%BD%D0%B7%D0%B8%D1%8F-GPL--3.0-blue)](LICENSE)
![Источники](https://img.shields.io/badge/dynamic/yaml?url=https%3A%2F%2Fraw.githubusercontent.com%2FDezFix%2Fhanten-parsers%2Frefs%2Fheads%2Fmaster%2F.github%2Fsummary.yaml&query=total&label=%D0%B8%D1%81%D1%82%D0%BE%D1%87%D0%BD%D0%B8%D0%BA%D0%B8&color=blue)
![Ранобэ](https://img.shields.io/badge/dynamic/yaml?url=https%3A%2F%2Fraw.githubusercontent.com%2FDezFix%2Fhanten-parsers%2Frefs%2Fheads%2Fmaster%2F.github%2Fsummary.yaml&query=novels&label=%D1%80%D0%B0%D0%BD%D0%BE%D0%B1%D1%8D&color=blue)

[English](README.md) · **Русский**

[Версии](https://jitpack.io/#DezFix/hanten-parsers) · [Приложение Hanten](https://github.com/DezFix/Hanten) · [Сообщить о сломанном источнике](https://github.com/DezFix/hanten-parsers/issues)

</div>

Библиотека открывает сайты с мангой и ранобэ через один общий API: каталог, поиск, описание тайтла, главы и страницы. На ней работает приложение [Hanten](https://github.com/DezFix/Hanten), и вы можете использовать её в своём проекте.

## Возможности

- **Один API для всех сайтов.** Ваш код не зависит от того, как устроен конкретный сайт.
- **Сначала русские и украинские источники.** Их проверяют первыми и чинят быстрее всего.
- **Другие языки.** Эти источники пришли из исходного проекта, их чинят, когда пользователи сообщают о проблемах.
- **Манга и ранобэ.** Источники ранобэ отдают главу текстом.
- **Зеркала.** Домен источника можно сменить, не меняя код.

## Установка

1. Добавьте JitPack в репозитории корневого `build.gradle`:

```groovy
allprojects {
    repositories {
        maven { url 'https://jitpack.io' }
    }
}
```

2. Добавьте зависимость. Последняя версия указана на [JitPack](https://jitpack.io/#DezFix/hanten-parsers).

| Проект | Что добавить |
|---|---|
| Java или Kotlin | Только зависимость |
| Android | Зависимость без `org.json` и [desugaring](https://developer.android.com/studio/write/java8-support#library-desugaring) с [поддержкой NIO](https://developer.android.com/studio/write/java11-nio-support-table) |

Для Java или Kotlin:

```groovy
dependencies {
    implementation("com.github.DezFix:hanten-parsers:$parsers_version")
}
```

Для Android:

```groovy
dependencies {
    implementation("com.github.DezFix:hanten-parsers:$parsers_version") {
        exclude group: 'org.json', module: 'json'
    }
}
```

## Быстрый старт

1. Унаследуйте `MangaLoaderContext`: он даёт парсерам сеть, cookies, JavaScript и обработку картинок. Есть готовый пример [для Android](https://github.com/DezFix/Hanten/blob/devel/app/src/main/kotlin/hanten/wre/app/core/parser/MangaLoaderContextImpl.kt).
2. Создайте парсер нужного источника:

```kotlin
val parser = mangaLoaderContext.newParserInstance(MangaParserSource.REMANGA)
```

3. Получите список тайтлов:

```kotlin
val titles = parser.getList(0, SortOrder.POPULARITY, MangaListFilter.EMPTY)
```

## Ограничения

- **Источники ломаются.** Сайты меняются и закрываются. Если источник не работает, сообщите его название и что именно сломано: каталог, поиск, описание или страницы.
- **Некоторые сайты просят пройти проверку или войти.** Это должно обрабатывать приложение, которое использует библиотеку.

Библиотека не хранит и не распространяет контент. Она только читает то, что опубликовали сайты, и её разработчики с этими сайтами не связаны. Запросы на удаление контента следует направлять владельцам этих сайтов.

## Документация

| Документ | О чём |
|---|---|
| [Как помочь](CONTRIBUTING.ru.md) | Как написать, проверить и отправить парсер |
| [Архитектура Hanten](https://github.com/DezFix/Hanten/blob/devel/docs/ARCHITECTURE.ru.md) | Как приложение использует библиотеку |

## Сборка

Нужен JDK 17.

```bash
git clone https://github.com/DezFix/hanten-parsers.git
cd hanten-parsers
./gradlew compileKotlin
```

## Поддержать

Библиотека бесплатная. Если она вам пригодилась, проект можно поддержать на [Ko-fi](https://ko-fi.com/dezfix).

## Лицензия

[GPL-3.0](LICENSE). Библиотека основана на [kotatsu-parsers-redo](https://github.com/Kotatsu-Redo/kotatsu-parsers-redo) проекта Kotatsu-Redo, пакет переименован в `hanten.wre.app.parsers`.
