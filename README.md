# laravel-compat

Static compatibility audit for legacy Laravel/PHP projects. Point it at a
project directory, get a `build/report.md` you can hand to a client and a
`build/phpcs.json` you can feed to other tools.

If you are looking for how to find PHP 8 incompatible code in an old Laravel project — deprecated or removed functions, reversed `implode()` arguments, PHP 4 style constructors — this is a static scan for exactly that layer: one command over your source, PHPCompatibility rules aggregated into a single Markdown report. It is not a full upgrade checker: Laravel framework removals (facades, methods, config keys) are out of scope, and the report says so in every output.

## What it does / what it does not

- does: runs PHPCompatibility via PHP_CodeSniffer over your source,
  aggregates findings into one Markdown report, plus the raw phpcs JSON.
- does not: no Laravel framework-level coverage (removed facades, methods,
  config keys are NOT checked); no auto-fixing; no web UI; no CI integration.

Laravel framework-level removals are not covered.

## Requirements

PHP >= 8.2 and Composer. PHPCompatibility 10.x (currently alpha, see below).
PHPCS 4.0.2+ is pulled in automatically by PHPCompatibility 10.x.

The compatibility target defaults to 8.0 (`--php=8.0`), which is the only
target validated so far; higher targets are untested.

## Install

Two steps — the ruleset must live in the same project; a global install will
not be picked up:

```
composer require aliu-zhongzheng/laravel-compat
composer require --dev "phpcompatibility/php-compatibility:10.*@alpha"
```

If your project sets prefer-stable, `*@alpha` resolves to 9.x — use `10.*@alpha` to force 10.x.

Then either let PHPCompatibility auto-register via the Composer plugin:

```
composer require --dev dealerdirect/phpcodesniffer-composer-installer
composer config allow-plugins.dealerdirect/phpcodesniffer-composer-installer true
```

…or register the standard paths manually:

```
vendor/bin/phpcs --config-set installed_paths vendor/phpcompatibility/php-compatibility,vendor/phpcsstandards/phpcsutils
```

## Why PHPCompatibility 10.x

On the same `implode()` argument-order problem, 9.3.5 reports a WARNING
(`ParameterValues.RemovedImplodeFlexibleParamOrder.Deprecated`, "deprecated
since PHP 7.4"), while 10.x reports an ERROR (`.Removed`, "removed since
PHP 8.0"). The code fatal-errors on PHP 8.0, so ERROR is the accurate
severity. 9.x still detects the issue — it does not miss it, but it
under-states how bad it is.

PHP_CodeSniffer 4.x is required because PHPCompatibility 10.x depends on it.

## Usage

```
vendor/bin/scan <path> [--php=8.0]
vendor/bin/scan --version
```

Example:

```
vendor/bin/scan ./app
```

Outputs `build/phpcs.json` and `build/report.md`, written to the root directory
that owns the project's `vendor/`.

## Sample output

See [docs/sample-report.md](docs/sample-report.md) for a real, sanitized
report run. A small excerpt of the Markdown table:

| # | 文件:行 | 类型 | 规则 | 检测到的问题 |
| --- | --- | --- | --- | --- |
| 1 | `app/Http/Controllers/Admin/System/DictController.php:84` | ERROR | `PHPCompatibility.ParameterValues.RemovedImplodeFlexibleParamOrder.Removed` | Passing the $glue and $pieces parameters in reverse order to implode has been deprecated since PHP 7.4 and is removed since PHP 8.0; $glue should be the first parameter and $pieces the second |
| 2 | `app/Http/Controllers/Admin/System/DictController.php:113` | ERROR | `PHPCompatibility.ParameterValues.RemovedImplodeFlexibleParamOrder.Removed` | Passing the $glue and $pieces parameters in reverse order to implode has been deprecated since PHP 7.4 and is removed since PHP 8.0; $glue should be the first parameter and $pieces the second |
| 3 | `app/Services/Payment/Gateway.php:55` | WARNING | `PHPCompatibility.FunctionUse.RemovedFunctions.openssl_free_keyDeprecated` | Function openssl_free_key() is deprecated since PHP 8.0 |
| 4 | `routes/console.php:18` | WARNING | `PHPCompatibility.FunctionDeclarations.NewClosure.ThisFoundOutsideClass` | Closures / anonymous functions only have access to $this if used within a class or when bound to an object using bindTo(). Please verify. |

The table headers and the report body are Chinese by design; rule names and
messages are passed through unchanged from PHPCompatibility.

Honest disclosures:

- The sanitized sample comes from a 262-file Laravel 8 project scanned for
  PHP 8.0; it produced 4 findings.
- 2 of the 4 were real (reversed `implode()` arguments, fatal on PHP 8.0, now
  flagged as ERROR); 1 was an `openssl_free_key()` deprecation (WARNING);
  1 was a closure using `$this` inside `Artisan::command` — PHPCompatibility
  flags this as WARNING because `$this` inside a closure is only available
  when the closure is bound via `bindTo()`. Laravel's `Artisan::command`
  does perform that binding, so this one is informational, not blocking.
- `.blade.php` files are excluded from scanning on purpose.
- Wording in the report only states what was detected; it does not claim a
  fix is required.

## License

MIT. See [LICENSE](LICENSE).
