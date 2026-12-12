# lmctl-ai/.github

This repository hosts the [lmctl-ai organization profile](profile/README.md)
and the [oldglibc composite action](actions/oldglibc/README.md) used by
release maintainers to build and check Linux binaries for older glibc.

## Relationships

```repo-map
repo: lmctl-ai/.github
```

Repositories that use the action declare the dependency in their own
`AGENTS.md` files. The action can optionally install the published
`@lmctl-ai/lmctl` package for builds that use `lmscript`.

## Build and test

The action builds its image on a Linux runner with Docker. To build the
default x86-64 image locally, run this from the repository root:

```sh
docker build -t oldglibc actions/oldglibc
```

To smoke-test the checker without Docker, use Python 3, GNU `readelf`,
and a dynamically linked glibc `/bin/true`:

```sh
python3 actions/oldglibc/check-glibc.py --max 999 /bin/true
python3 actions/oldglibc/check-glibc.py --max 0 /bin/true
```

The first command should exit 0. The second should report that the
required glibc version exceeds the limit and exit 1.
