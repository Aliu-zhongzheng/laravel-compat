# PHP 兼容性体检报告

- 扫描目录：`./example-laravel-app`
- 检测目标：PHP 8.0（PHPCompatibility 静态检查，只覆盖 PHP 语言层）
- 扫描文件：262 个（示例项目）
- 命中条数：4 条（error 2 / warning 2）
- 生成时间：2026-12-04
- 覆盖范围说明：框架层（Laravel 各版本移除的门面/方法/配置项）未覆盖，本报告只反映 PHP 语言层检测结果。

| # | 文件:行 | 类型 | 规则 | 检测到的问题 |
| --- | --- | --- | --- | --- |
| 1 | `app/Http/Controllers/Admin/System/DictController.php:84` | ERROR | `PHPCompatibility.ParameterValues.RemovedImplodeFlexibleParamOrder.Removed` | Passing the $glue and $pieces parameters in reverse order to implode has been deprecated since PHP 7.4 and is removed since PHP 8.0; $glue should be the first parameter and $pieces the second |
| 2 | `app/Http/Controllers/Admin/System/DictController.php:113` | ERROR | `PHPCompatibility.ParameterValues.RemovedImplodeFlexibleParamOrder.Removed` | Passing the $glue and $pieces parameters in reverse order to implode has been deprecated since PHP 7.4 and is removed since PHP 8.0; $glue should be the first parameter and $pieces the second |
| 3 | `app/Services/Payment/Gateway.php:55` | WARNING | `PHPCompatibility.FunctionUse.RemovedFunctions.openssl_free_keyDeprecated` | Function openssl_free_key() is deprecated since PHP 8.0 |
| 4 | `routes/console.php:18` | WARNING | `PHPCompatibility.FunctionDeclarations.NewClosure.ThisFoundOutsideClass` | Closures / anonymous functions only have access to $this if used within a class or when bound to an object using bindTo(). Please verify. |

共 4 条。措辞只陈述检测结果，不代表必须修改；是否影响取决于实际调用路径。
