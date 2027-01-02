# AGENTS.md — PdfFileNamer

FacturaScripts plugin (2025.43+, PHP 8.1+) that names the exported PDF from a pattern per document
type, such as `{customer}-{code}`. `CLAUDE.md` only imports this file.

## How it fits together

| Path | Purpose |
|---|---|
| `Lib/FilenameBuilder.php` | Pattern + document → safe file name. All the logic is here |
| `Extension/Lib/Export/PDFExport.php` | Main path: sets the name while the PDF is built |
| `Extension/Controller/EditController.php` | Compatibility path: rewrites `Content-Disposition` after the export |
| `XMLView/SettingsPdfFileNamer.xml` | Settings form, one `pattern_<Model>` field per document type |
| `Extension/View/MenuTemplate_JsFooter_100.html.twig` | Help with the tokens, shown on that form |
| `Init.php` | Registers the extensions and creates the settings group |

There are two paths because some plugins, such as PlantillasPDF, replace `PDFExport` with a class
that takes no extensions. `Init.php` checks for `addExtension()` first: registering without that
check breaks the rebuild of the plugins.

`ExportBase::$fileName` is private and `setFileName()` only works while it is empty, so the main
path writes it by reflection from the `qrSubtitleHeader` and `qrSubtitleAfterLines` hooks.

To add a token, add it to `extractTokens()`, to the help template and to both translation files. To
add a document type, add its field to the XML view and its key to `Init::update()`.

## Rules

- Keep `sanitize()` as the last step: the name ends up in a header and on disk.
- An empty pattern means the standard FacturaScripts name.
- Extension methods return a `Closure`; inside it, `$this` is the extended object.
- Every visible text is a translation key present in `es_ES.json` and `en_EN.json`.
- Never modify the core. Code and comments in English, `declare(strict_types=1)`, PSR-12, 120
  characters per line.
- Keep changes small and existing behavior intact, and update the tests of what you touch.

## Commands

They need Docker and start the containers themselves.

```bash
make upd         # http://localhost:8082
make format      # PHP CS Fixer, rewrites files
make lint        # PHPCS, must be clean
make test        # PHPUnit inside the container
make package VERSION=2   # ZIP with git archive; the version is an integer
```

Tests are in `Test/main/` and CI runs them on PHP 8.1–8.5. The ZIP leaves out what `.gitattributes`
marks `export-ignore`: add any new development file there.
