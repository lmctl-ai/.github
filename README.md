# lmctl-ai/.github

Organization profile and reusable Linux release-build tooling for lmctl-ai.

The [organization profile](profile/README.md) introduces the lmctl-ai scientific
computing tools and their examples. Release maintainers can use the
[`oldglibc` GitHub Action](actions/oldglibc/README.md) to build Linux binaries
in a glibc 2.28 environment and check the glibc symbol versions they require.

## Build and use

The action builds its container image on a Linux runner with Docker. Pin the
action to a full commit SHA and run it after checking out your project. Set
`run` to your build command and `check` to the resulting ELF paths or globs.
The `max-glibc` input defaults to `2.28`. An optional `lmctl-version` input
installs `@lmctl-ai/lmctl` in the image for builds that use `lmscript`.

To build the same image locally on an x86-64 Linux machine with Docker, run
this from the repository root:

```sh
docker build -t oldglibc actions/oldglibc
```

## Test the glibc checker

Run the checker from the repository root on a glibc-based Linux system with
Python 3, GNU `readelf`, and a dynamically linked `/bin/true`:

```sh
python3 actions/oldglibc/check-glibc.py --max 999 /bin/true
python3 actions/oldglibc/check-glibc.py --max 0 /bin/true
```

The first command prints the detected glibc requirement and exits successfully.
The second reports that the binary exceeds the limit and exits with status 1.
For a release check, use your supported glibc ceiling and your built binary.

## Layout

- [profile/README.md](profile/README.md) is the GitHub organization profile.
- [actions/oldglibc/action.yml](actions/oldglibc/action.yml) defines the composite action.
- [actions/oldglibc/Dockerfile](actions/oldglibc/Dockerfile) defines the build image.
- [actions/oldglibc/check-glibc.py](actions/oldglibc/check-glibc.py) checks ELF symbol versions.

## License

[MIT](LICENSE).
