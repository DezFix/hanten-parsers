# Contributing

**English** · [Русский](CONTRIBUTING.ru.md)

How to add a source or fix a broken one.

## What you need

- [Kotlin](https://kotlinlang.org/) and the basics of web scraping: [jsoup](https://jsoup.org/) or JSON APIs.
- JDK 17 and [IntelliJ IDEA](https://www.jetbrains.com/idea/) or [Android Studio](https://developer.android.com/studio).

You do not need an Android device: parsers are written and tested right in this project. For a final check you can use the Hanten app.

## Where things are

Everything is in `src/main/kotlin/hanten/wre/app/parsers/`.

| Path | What it holds |
|---|---|
| `MangaParser.kt` | The parser API. All its members are documented |
| `core` | Base classes with and without pagination |
| `site/<language>` | Parsers of separate sites |
| `site/<engine>` | Common classes for sites on one engine, for example `madara` |
| `site/novel` | Novel sources |
| `util` | Extensions for jsoup, JSON and coroutines |

![Diagram of the parser classes](docs/parser_classes.png)

## Write a parser

1. **Study the site.** Look for an API first. If there is no documentation, [check the network requests](https://firefox-source-docs.mozilla.org/devtools-user/) in the browser.
2. **Choose the base class.**

| The site | Base class |
|---|---|
| Works on a known engine | The class of this engine, for example `MadaraParser` |
| Splits the list into pages | `PagedMangaParser` |
| Shows everything on one page | `SinglePageMangaParser` |
| Uses an offset | `AbstractMangaParser` |

3. **Create the class.** It has one constructor parameter, `MangaLoaderContext`, and the `MangaSourceParser` annotation with the name, title and language of the source.
4. **Look at similar parsers:**

| Approach | Example |
|---|---|
| JSON API | [DesuMeParser](src/main/kotlin/hanten/wre/app/parsers/site/ru/DesuMeParser.kt) |
| GraphQL | [AnibelParser](src/main/kotlin/hanten/wre/app/parsers/site/be/AnibelParser.kt) |
| HTML | [MangaTownParser](src/main/kotlin/hanten/wre/app/parsers/site/en/MangaTownParser.kt) |

## Rules

- **Do not write the domain in the code.** Set the default one in `configKeyDomain` and use `domain`.
- **IDs must be unique and not depend on the domain.** Use `generateUid` with a relative URL or the site's own ID. Otherwise readers lose their history when the site moves.
- **`availableSortOrders` must not be empty.** If the site has no sorting, specify the most suitable value.
- **Use the extensions from `util`** instead of plain jsoup functions: they handle `null` better and give clearer errors.
- **If there is no direct link to an image,** put an intermediate URL in `Page.url` and get the direct one in `getPageUrl`.
- **Check optional fields with `assert`,** for example `assert(author != null)`. It does not affect users but helps to find mistakes in tests.
- **To change requests and responses,** override `intercept`. It also works for images.

## Test

1. In [`MangaSources.kt`](src/test/kotlin/hanten/wre/app/parsers/MangaSources.kt), add the name of your source to `names`. Do not commit this change.
2. Run the test. It works with the real site:

```bash
./gradlew test --tests "hanten.wre.app.parsers.MangaParserTest"
```

3. If you need a readable HTML report, run `./gradlew generateTestsReport`.

[`RuUaRevisionTest`](src/test/kotlin/hanten/wre/app/parsers/site/revision/RuUaRevisionTest.kt) checks the Russian and Ukrainian sources at once.

## Pull request

Open a pull request to `master` and write which source you added or fixed. CI compiles the project and runs tests that do not need the network. The check of live sites is started by hand, because some of them block CI servers.

The build updates `.github/summary.yaml` with the number of sources. Commit it only if you added or removed a source.

If you change a document, change its copy in the other language too.

## Questions

Open an [issue](https://github.com/DezFix/hanten-parsers/issues). Problems with the app itself go to the [Hanten repository](https://github.com/DezFix/Hanten/issues).
