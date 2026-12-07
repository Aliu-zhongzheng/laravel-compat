# Changelog

## v0.3.0

- **breaking**: PHPCompatibility is no longer installed with the package.
  Install it separately as a second Composer step:
  `composer require --dev "phpcompatibility/php-compatibility:*@alpha"`.
  Running `scan` without the ruleset now prints a copy-pasteable install
  command and exits with code 2.
- **added**: When phpcs fails with "coding standard is not installed", scan
  prints the `phpcs --config-set installed_paths` registration command.
- **added**: A one-line warning on STDERR when PHPCompatibility 9.x is
  detected, since 9.x lacks sniffs added in 10.0.0 (e.g.
  `RemovedImplodeFlexibleParamOrder`) and would under-report fatal issues.
- **fixed**: `composer require aliu-zhongzheng/laravel-compat` failed in
  projects with `minimum-stability=stable` because v0.2.0 depended on
  `phpcompatibility/php-compatibility:^10.0.0@dev`. Moving the dependency
  to `suggest` resolves the stability conflict and lets users pick the
  ruleset version explicitly.
