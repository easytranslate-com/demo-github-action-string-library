# EasyTranslate GitHub Action — Demo

This repository demonstrates how to localize source strings straight from GitHub using the
[EasyTranslate strings-library action](https://github.com/easytranslate-com/strings-library-github-action).

The source strings live in [`resources/files/en/`](resources/files/en) as flat JSON files.
Three label-triggered workflows synchronize them with an EasyTranslate String Library:

| Label on a PR | Workflow | What happens |
|---|---|---|
| `push-easytranslate-strings` | [push.yml](.github/workflows/push.yml) | Source strings are sent to the String Library |
| `pull-easytranslate-strings` | [pull.yml](.github/workflows/pull.yml) | Translations come back as `resources/files/da/…`, `resources/files/de/…`, committed to the PR |
| `download-easytranslate-strings` | [download.yml](.github/workflows/download.yml) | The whole library is downloaded as one file per language |

## Demo flow

1. Open a pull request that adds or changes keys in `resources/files/en/*.json`
2. Add the **`push-easytranslate-strings`** label → the strings appear in the String Library
3. Translate them on the EasyTranslate platform (manually or via an automation workflow)
4. Add the **`pull-easytranslate-strings`** label → the PR is updated with the translated files
5. Merge — your repository now carries `en`, `da` and `de` files with the same structure

## Notes

- JSON files must use **flat keys** (`"checkout.title": "…"`), not nested objects
- The language of a file is detected from its path: `files/<lang>/…` or `<lang>.json`
- Required repository secrets: `EASYTRANSLATE_API_ACCESS_TOKEN` (EasyTranslate API token) and
  `ACCESS_TOKEN` (a GitHub token with write access, used to commit translations back to the PR)
