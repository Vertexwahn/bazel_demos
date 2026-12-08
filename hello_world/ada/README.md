<!--
SPDX-FileCopyrightText: 2026 Julian Amann <dev@vertexwahn.de>
SPDX-License-Identifier: Apache-2.0
-->

# Notes

Run hello_world application:

```shell
bazel run //:hello_world
```

[rules_ada](https://github.com/periareon/rules_ada) downloads a hermetic GNAT
toolchain, so no Ada compiler needs to be installed.
