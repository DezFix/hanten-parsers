<div align="center">

<img src="https://raw.githubusercontent.com/DezFix/Hanten/devel/metadata/en-US/icon.png" width="120" alt="Hanten logo">

# Hanten parsers

**Library of manga and light novel sources for JVM and Android**

[![JitPack](https://jitpack.io/v/DezFix/hanten-parsers.svg)](https://jitpack.io/#DezFix/hanten-parsers)
[![License](https://img.shields.io/badge/license-GPL--3.0-blue)](LICENSE)
![Manga](https://img.shields.io/badge/dynamic/yaml?url=https%3A%2F%2Fraw.githubusercontent.com%2FDezFix%2Fhanten-parsers%2Frefs%2Fheads%2Fmaster%2F.github%2Fsummary.yaml&query=total&label=sources&color=blue)
![Novels](https://img.shields.io/badge/dynamic/yaml?url=https%3A%2F%2Fraw.githubusercontent.com%2FDezFix%2Fhanten-parsers%2Frefs%2Fheads%2Fmaster%2F.github%2Fsummary.yaml&query=novels&label=novel%20sources&color=blue)

**English** · [Русский](README.ru.md)

[Versions](https://jitpack.io/#DezFix/hanten-parsers) · [Hanten app](https://github.com/DezFix/Hanten) · [Report a broken source](https://github.com/DezFix/hanten-parsers/issues)

</div>

The library opens manga and novel sites through one common API: catalog, search, title details, chapters and pages. The [Hanten](https://github.com/DezFix/Hanten) app works on it, and you can use it in your own project.

## Features

- **One API for all sites.** Your code does not depend on how a particular site works.
- **Russian and Ukrainian sources first.** They are tested first and fixed fastest.
- **Other languages.** These sources came from the original project and are fixed when users report problems.
- **Manga and novels.** Novel sources return a chapter as text.
- **Mirrors.** The domain of a source can be changed without changing the code.

## Install

1. Add JitPack to the repositories in the root `build.gradle`:

```groovy
allprojects {
    repositories {
        maven { url 'https://jitpack.io' }
    }
}
```

2. Add the dependency. The latest version is on [JitPack](https://jitpack.io/#DezFix/hanten-parsers).

| Project | What to add |
|---|---|
| Java or Kotlin | Only the dependency |
| Android | The dependency without `org.json` and [desugaring](https://developer.android.com/studio/write/java8-support#library-desugaring) with [NIO support](https://developer.android.com/studio/write/java11-nio-support-table) |

For Java or Kotlin:

```groovy
dependencies {
    implementation("com.github.DezFix:hanten-parsers:$parsers_version")
}
```

For Android:

```groovy
dependencies {
    implementation("com.github.DezFix:hanten-parsers:$parsers_version") {
        exclude group: 'org.json', module: 'json'
    }
}
```

## Quick start

1. Extend `MangaLoaderContext`: it gives parsers the network, cookies, JavaScript and image processing. There is a ready example [for Android](https://github.com/DezFix/Hanten/blob/devel/app/src/main/kotlin/hanten/wre/app/core/parser/MangaLoaderContextImpl.kt).
2. Create a parser of the source you need:

```kotlin
val parser = mangaLoaderContext.newParserInstance(MangaParserSource.REMANGA)
```

3. Get the list of titles:

```kotlin
val titles = parser.getList(0, SortOrder.POPULARITY, MangaListFilter.EMPTY)
```

## Limitations

- **Sources break.** Sites change and close. If a source does not work, tell us its name and what fails: catalog, search, details or pages.
- **Some sites ask for a check or sign-in.** The app that uses the library has to handle this.

The library does not store or distribute content. It only reads what sites have published, and its developers are not affiliated with these sites. Requests to remove content should go to the owners of those sites.

## Documentation

| Document | What it covers |
|---|---|
| [Contributing](CONTRIBUTING.md) | How to write, test and submit a parser |
| [Hanten architecture](https://github.com/DezFix/Hanten/blob/devel/docs/ARCHITECTURE.md) | How the app uses the library |

## Build

You need JDK 17.

```bash
git clone https://github.com/DezFix/hanten-parsers.git
cd hanten-parsers
./gradlew compileKotlin
```

## Support

The library is free. If you find it useful, you can support it on [Ko-fi](https://ko-fi.com/dezfix).

## License

[GPL-3.0](LICENSE). The library is based on [kotatsu-parsers-redo](https://github.com/Kotatsu-Redo/kotatsu-parsers-redo) by the Kotatsu-Redo project, with the package renamed to `hanten.wre.app.parsers`.
