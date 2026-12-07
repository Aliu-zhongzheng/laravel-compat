# Changelog

## v0.3.2

- fixed: `"10.*@alpha"` is required to install 10.x when the project sets prefer-stable; `*@alpha` silently resolves to 9.3.5
- fixed: unregistered-ruleset hint never fired because phpcs writes that error to stdout, not stderr

## v0.3.1

- docs: correct the 9.x versus 10.x comparison; 9.x does not miss checks, it under-states severity

## v0.3.0

- **breaking**: PHPCompatibility is no longer installed with the package.
  Install it separately as a second Composer step:
  `composer require --dev "phpcompatibility/php-compatibility:*@alpha"`.
  Running `scan` without the ruleset now prints a copy-pasteable install
  command and exits with code 2.
- **added**: clear install instructions when the ruleset is missing,
  registration hint when it is not registered, and a notice when 9.x is
  in use (9.x detects the same issues but reports PHP 8.0 fatals as
  WARNING rather than ERROR)
- **fixed**: `composer require aliu-zhongzheng/laravel-compat` failed in
  projects with `minimum-stability=stable` because v0.2.0 depended on
  `phpcompatibility/php-compatibility:^10.0.0@dev`. Moving the dependency
  to `suggest` resolves the stability conflict and lets users pick the
  ruleset version explicitly.
