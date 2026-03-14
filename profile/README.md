# Nextline

## Packages

| Package                                             | Language   | Release                                                             | Build                                                               | Coverage                                                                                |
| :-------------------------------------------------- | :--------- | :------------------------------------------------------------------ | :------------------------------------------------------------------ | --------------------------------------------------------------------------------------- |
| [**apluggy**][apluggy:repo]                         | Python     | [![PyPI][apluggy:pypi-badge]][apluggy:pypi]                         | [![Test][apluggy:test-badge]][apluggy:test]                         | [![codecov][apluggy:coverage-badge]][apluggy:coverage]                                  |
| [**nextline-test-utils**][nextline-test-utils:repo] | Python     | [![PyPI][nextline-test-utils:pypi-badge]][nextline-test-utils:pypi] | [![Test][nextline-test-utils:test-badge]][nextline-test-utils:test] | [![codecov][nextline-test-utils:coverage-badge]][nextline-test-utils:coverage]          |
| [**nextline**][nextline:repo]                       | Python     | [![PyPI][nextline:pypi-badge]][nextline:pypi]                       | [![Test][nextline:test-badge]][nextline:test]                       | [![codecov][nextline:coverage-badge]][nextline:coverage] <sup>[†](#note-coverage)</sup> |
| [**nextline-graphql**][nextline-graphql:repo]       | Python     | [![PyPI][nextline-graphql:pypi-badge]][nextline-graphql:pypi]       | [![Test][nextline-graphql:test-badge]][nextline-graphql:test]       | [![codecov][nextline-graphql:coverage-badge]][nextline-graphql:coverage]                |
| [**nextline-rdb**][nextline-rdb:repo]               | Python     | [![PyPI][nextline-rdb:pypi-badge]][nextline-rdb:pypi]               | [![Test][nextline-rdb:test-badge]][nextline-rdb:test]               | [![codecov][nextline-rdb:coverage-badge]][nextline-rdb:coverage]                        |
| [**nextline-schedule**][nextline-schedule:repo]     | Python     | [![PyPI][nextline-schedule:pypi-badge]][nextline-schedule:pypi]     | [![Test][nextline-schedule:test-badge]][nextline-schedule:test]     | [![codecov][nextline-schedule:coverage-badge]][nextline-schedule:coverage]              |
| [**nextline-alert**][nextline-alert:repo]           | Python     | [![PyPI][nextline-alert:pypi-badge]][nextline-alert:pypi]           | [![Test][nextline-alert:test-badge]][nextline-alert:test]           | [![codecov][nextline-alert:coverage-badge]][nextline-alert:coverage]                    |
| [**nextline-web**][nextline-web:repo]               | TypeScript | [![npm][nextline-web:npm-badge]][nextline-web:npm]                  | [![Unit][nextline-web:test-badge]][nextline-web:test]               |                                                                                         |

<a id="note-coverage"></a> <sup>†</sup> **Note on Nextline coverage**: The
codecov coverage shown in the badge is underestimated because _nextline_
uses the [trace
function](https://docs.python.org/3/library/sys.html#sys.settrace).

[apluggy:repo]: https://github.com/nextline-dev/apluggy
[apluggy:pypi-badge]: https://img.shields.io/pypi/v/apluggy.svg
[apluggy:pypi]: https://pypi.org/project/apluggy/
[apluggy:test-badge]: https://github.com/nextline-dev/apluggy/actions/workflows/unit-test.yml/badge.svg
[apluggy:test]: https://github.com/nextline-dev/apluggy/actions/workflows/unit-test.yml
[apluggy:coverage-badge]: https://codecov.io/gh/nextline-dev/apluggy/branch/main/graph/badge.svg
[apluggy:coverage]: https://codecov.io/gh/nextline-dev/apluggy

[nextline-test-utils:repo]: https://github.com/nextline-dev/nextline-test-utils
[nextline-test-utils:pypi-badge]: https://img.shields.io/pypi/v/nextline-test-utils.svg
[nextline-test-utils:pypi]: https://pypi.org/project/nextline-test-utils/
[nextline-test-utils:test-badge]: https://github.com/nextline-dev/nextline-test-utils/actions/workflows/unit-test.yml/badge.svg
[nextline-test-utils:test]: https://github.com/nextline-dev/nextline-test-utils/actions/workflows/unit-test.yml
[nextline-test-utils:coverage-badge]: https://codecov.io/gh/nextline-dev/nextline-test-utils/branch/main/graph/badge.svg
[nextline-test-utils:coverage]: https://codecov.io/gh/nextline-dev/nextline-test-utils

[nextline:repo]: https://github.com/nextline-dev/nextline
[nextline:pypi-badge]: https://img.shields.io/pypi/v/nextline.svg
[nextline:pypi]: https://pypi.org/project/nextline/
[nextline:test-badge]: https://github.com/nextline-dev/nextline/actions/workflows/unit-test.yml/badge.svg
[nextline:test]: https://github.com/nextline-dev/nextline/actions/workflows/unit-test.yml
[nextline:coverage-badge]: https://codecov.io/gh/nextline-dev/nextline/branch/main/graph/badge.svg
[nextline:coverage]: https://codecov.io/gh/nextline-dev/nextline

[nextline-graphql:repo]: https://github.com/nextline-dev/nextline-graphql
[nextline-graphql:pypi-badge]: https://img.shields.io/pypi/v/nextline-graphql.svg
[nextline-graphql:pypi]: https://pypi.org/project/nextline-graphql/
[nextline-graphql:test-badge]: https://github.com/nextline-dev/nextline-graphql/actions/workflows/unit-test.yml/badge.svg
[nextline-graphql:test]: https://github.com/nextline-dev/nextline-graphql/actions/workflows/unit-test.yml
[nextline-graphql:coverage-badge]: https://codecov.io/gh/nextline-dev/nextline-graphql/branch/main/graph/badge.svg
[nextline-graphql:coverage]: https://codecov.io/gh/nextline-dev/nextline-graphql

[nextline-rdb:repo]: https://github.com/nextline-dev/nextline-rdb
[nextline-rdb:pypi-badge]: https://img.shields.io/pypi/v/nextline-rdb.svg
[nextline-rdb:pypi]: https://pypi.org/project/nextline-rdb/
[nextline-rdb:test-badge]: https://github.com/nextline-dev/nextline-rdb/actions/workflows/unit-test.yml/badge.svg
[nextline-rdb:test]: https://github.com/nextline-dev/nextline-rdb/actions/workflows/unit-test.yml
[nextline-rdb:coverage-badge]: https://codecov.io/gh/nextline-dev/nextline-rdb/branch/main/graph/badge.svg
[nextline-rdb:coverage]: https://codecov.io/gh/nextline-dev/nextline-rdb

[nextline-schedule:repo]: https://github.com/nextline-dev/nextline-schedule
[nextline-schedule:pypi-badge]: https://img.shields.io/pypi/v/nextline-schedule.svg
[nextline-schedule:pypi]: https://pypi.org/project/nextline-schedule/
[nextline-schedule:test-badge]: https://github.com/nextline-dev/nextline-schedule/actions/workflows/unit-test.yml/badge.svg
[nextline-schedule:test]: https://github.com/nextline-dev/nextline-schedule/actions/workflows/unit-test.yml
[nextline-schedule:coverage-badge]: https://codecov.io/gh/nextline-dev/nextline-schedule/branch/main/graph/badge.svg
[nextline-schedule:coverage]: https://codecov.io/gh/nextline-dev/nextline-schedule

[nextline-alert:repo]: https://github.com/nextline-dev/nextline-alert
[nextline-alert:pypi-badge]: https://img.shields.io/pypi/v/nextline-alert.svg
[nextline-alert:pypi]: https://pypi.org/project/nextline-alert/
[nextline-alert:test-badge]: https://github.com/nextline-dev/nextline-alert/actions/workflows/unit-test.yml/badge.svg
[nextline-alert:test]: https://github.com/nextline-dev/nextline-alert/actions/workflows/unit-test.yml
[nextline-alert:coverage-badge]: https://codecov.io/gh/nextline-dev/nextline-alert/branch/main/graph/badge.svg
[nextline-alert:coverage]: https://codecov.io/gh/nextline-dev/nextline-alert

[nextline-web:repo]: https://github.com/nextline-dev/nextline-web
[nextline-web:npm-badge]: https://img.shields.io/npm/v/nextline-web
[nextline-web:npm]: https://www.npmjs.com/package/nextline-web
[nextline-web:test-badge]: https://github.com/nextline-dev/nextline-web/actions/workflows/unit-test.yml/badge.svg
[nextline-web:test]: https://github.com/nextline-dev/nextline-web/actions/workflows/unit-test.yml
