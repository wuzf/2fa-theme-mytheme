# 2FA Community Themes

**[Try themes online](https://2fa-themes.pages.dev/)**

This public repository hosts community themes for [2FA](https://github.com/wuzf/2fa). Authors submit complete theme packages through pull requests. Once a maintainer reviews and merges a submission, users can select the theme directly in any version of 2FA that supports the community catalog.

<!-- README_LANGUAGE_NAV_START -->

**[English](README.md)** · [简体中文](docs/zh-CN/README.md) · [繁體中文](docs/zh-TW/README.md) · [日本語](docs/ja/README.md) · [한국어](docs/ko/README.md) ·
[Deutsch](docs/de/README.md) · [Français](docs/fr/README.md) · [Español](docs/es/README.md) · [Português (Brasil)](docs/pt-BR/README.md) · [Italiano](docs/it/README.md) ·
[Русский](docs/ru/README.md) · [Türkçe](docs/tr/README.md) · [Bahasa Indonesia](docs/id/README.md) · [Tiếng Việt](docs/vi/README.md) · [ไทย](docs/th/README.md)

<!-- README_LANGUAGE_NAV_END -->

This repository stores the packages themselves. Authors can optionally link to their own repositories for reference. If an author renames or deletes a repository, makes it private or stops maintaining it, merged themes stay here and installed themes are unaffected.

## Using a theme

In 2FA, open **Settings → Appearance and themes → Themes → Community themes**. Choose a theme, preview it and apply it. Themes require 2FA 2.0.0 or later. Upgrade first if you use an older version. If the catalog is temporarily unavailable, download `themes/<manifest.id>/2fa-theme.zip` and import it under **Appearance and themes**.

You can import personal themes from a file or the URL of your own repository without listing them in the catalog.

To build a theme, start with [wuzf/2fa-theme-template](https://github.com/wuzf/2fa-theme-template). For formats and APIs, see [Custom themes](https://github.com/wuzf/2fa/blob/main/docs/THEMES.md) and [Full frontend themes and SDK](https://github.com/wuzf/2fa/blob/main/docs/THEME_APP_SDK.md) in the main project. Both guides are in Chinese.

## Submitting and updating themes

See the [contribution guide](CONTRIBUTING.md) (in Chinese) for the full procedure. Keep only the files for the current version of each theme.

```text
themes/<manifest.id>/
├── 2fa-theme.zip   Complete, installable theme package
├── theme.json      License identifier and optional author repository URL
└── LICENSE         Full text of the original license
```

To update a theme, replace the ZIP in the same directory and regenerate `catalog.json`. Do not add versioned directories, old ZIP files, submodules or Git LFS pointers. Maintainers use the Git history for review. The in-app catalog shows only the current version.

The generator reads the name, author, description, version and package ID from the ZIP and calculates its size and SHA-256 hash for `catalog.json`. The app downloads packages from this repository. It never contacts the author’s repository listed in the metadata or runs the author’s build scripts on the server.

## Repository checks

Run these commands with Node.js 22 or later.

```sh
npm ci --ignore-scripts
npm run catalog
npm run check
npm test
```

CI uses `pull_request_target` to run the workflow from the target branch. The validator and dependencies come from the exact base commit of the pull request. CI checks out the submitted branch as data only. The validator compares files one by one against the trusted base tree. A standard theme PR may change only `themes/**` and `catalog.json`. Adding, editing or deleting workflows, the validator, tests, dependency manifests, documentation or any other files fails the check. The validator also rejects links and any `node_modules` in the submission. The submitted branch’s `.gitignore` has no effect on the scope of the checks.

The validator also checks file formats, asset lists, hashes, the directory name against the theme ID, licenses and catalog consistency. The workflow has only `contents: read` permission. It never reads secrets, runs JavaScript or install scripts from the submitted branch, installs dependencies from the author’s repository or merges PRs automatically. Maintainers still review functionality, appearance, licensing of third-party assets and runtime behavior.

The tools in this repository use the [MIT](LICENSE) license. Each theme is governed by the license in its directory and package. Third-party fonts, images and other assets retain their original licenses.
