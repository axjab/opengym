# opengym

Our build of [openGym](https://github.com/DuarteSantos8/openGym). Upstream lives in `src/`, a git
submodule pinned to a release tag. Upstream's Dockerfiles are built unchanged.

```bash
do/build                           # pick a release, then build
OPENGYM_RELEASE=v1.4.5 do/build    # same, no prompts
```

Produces `ghcr.io/axjab/opengym-api:<version>` (coach target) and
`ghcr.io/axjab/opengym-web:<version>`. Nothing is pushed.
