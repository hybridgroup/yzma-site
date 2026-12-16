---
title: "llama.cpp versions"
linkTitle: "llama.cpp versions"
type: "docs"
weight: 80
description: >
  Which llama.cpp version goes with which yzma version.
---

Sometimes a change in `llama.cpp` breaks yzma. This page lists the known compatible versions.

For the current list, see [the README](https://github.com/hybridgroup/yzma#required-versions-of-llamacpp).

## Tagged releases

| llama.cpp | yzma |
| --- | --- |
| v0.3.0 | v1.25.0 |
| v0.4.0 | v1.26.0 to v1.26.1 |
| v0.4.1 | v1.27.0 |
| v0.5.0 | v1.28.0 |
| v0.6.0 | v1.29.0 to v1.29.1 |
| v0.7.0 | v1.30.0 |
| v0.8.0 | v1.31.0 |
| v0.9.0 | v1.32.0 |
| v1.0.0 | v1.33.0 |
| v1.1.0 | v1.34.0 |
| v1.1.1 | v1.35.0 |
| v1.2.0 | v1.36.0 |

A tagged release of yzma installs its own `llama.cpp` release by default. So `yzma install` with no `--version` flag gets the version in this table.

Use `-version latest` to get the most recent nightly build instead. A build from the `main` branch always uses the most recent nightly build.

## Nightly builds

| llama.cpp | yzma |
| --- | --- |
| up to b8864 | v1.12.0 |
| b8865 to b9179 | v1.13.0 |
| b9180 to b9459 | v1.14.1 |
| b9460 to b9540 | v1.15.0 |
| b9541 to b9548 | v1.16.0 |
| b9549 to b9561 | v1.16.1 |
| b9562 to b9611 | v1.17.0 |
| b9616 to b9749 | v1.17.1 |
| b9650 to b9978 | v1.18.0 |
| b9979 to b10103 | v1.19.0 |
| b10105 to b10211 | v1.20.0 to v1.21.0 |
| b10212 to b10257 | v1.22.0 |
| b10273 to b10544 | v1.23.0 |
| b10545 to b10779 | v1.24.0 to v1.25.0 |
| b10780 to b11410 | v1.26.0 to v1.28.0 |
| b11411 to b11479 | v1.29.0 to v1.29.1 |
| b11480 to b11959 | v1.30.0 |
| b11960 to b12190 | v1.31.0 to v1.32.0 |
| b12347 to b12423 | v1.33.0 |
| b12669 to b12919 | v1.34.0 |
| b12921 to b13171 | v1.35.0 |
| b13263 and later | v1.36.0 and later |

Builds b12191 to b12346 and b12424 to b12668 work with no tagged release of yzma.

## How yzma stays up to date

The yzma tests run automatically when there is a new release of `llama.cpp`. This catches breaking changes quickly.

`yzma-checker` also compares the FFI types and the constants of yzma against the headers of that release. See [Roadmap](/docs/reference/roadmap/).

## Find the current version

The most recent `llama.cpp` version:

```shell
yzma llama
```

The version in an installation:

```shell
yzma verify --lib /path/to/lib
```

The version file that the builder publishes:

```shell
curl -s https://hybridgroup.github.io/llama-cpp-builder/version.json
```

## Update the libraries

`llama.cpp` changes often. You can update the libraries without rebuilding your Go program, as long as `llama.cpp` makes no breaking change.

```shell
yzma install --lib /path/to/lib --upgrade
```

Check the table above first. If your yzma version is not in the row for that build, update yzma as well.
