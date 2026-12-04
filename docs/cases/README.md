# 三个真实公开仓库的体检结论

> 方法：同一个 CLI（`aliu-zhongzheng/laravel-compat`），目标版本统一 `--php=8.0`，排除 `vendor/`、`node_modules/`、`storage/`、`bootstrap/cache/`、`*_ide_helper*.php`、`*.blade.php`。
> 扫描日期：2026-12-04。仓库均为公开仓库，克隆后本地扫描，未修改对方代码。

| 案例 | 框架 | star | 最后提交 | 扫描文件 | 命中 | 其中真实阻塞点 |
| --- | --- | --- | --- | --- | --- | --- |
| mylxsw/wizard | 5.8 | 2267 | 2023-03-22 | 194 | 1 warning（闭包 `$this`，不构成阻塞） | 0 |
| Vuedo/vuedo | 5.2 | 2262 | 2020-10-01 | 102 | 0 | 0 |
| drehimself/laravel-ecommerce-example | 6.0 | 1018 | 2023-01-03 | 168 | 2 errors + 1 warning | 2（同一函数） |

**三个案例的共同局限（必须一起说）**：本工具只查 PHP 语言层。Laravel 5.2 / 5.8 / 6.0 升级到 8.x 的破坏性变更（门面、契约、调度器签名、配置项）**不在检测范围内**，报告里也写明了这一条。所以"零命中"不等于"可以直接升级"。

明细见同目录三份单案例文件。
