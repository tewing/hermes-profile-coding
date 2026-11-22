# hermes-profile-coding

Coding assistant Hermes profile. See `distribution.yaml` and `SOUL.md`.

Long-term memory is Hindsight (`memory.provider: hindsight`); point it at a
server with the `HINDSIGHT_*` variables so it shares a bank with the
deployment's other profiles. Hermes installs the `hindsight` plugin on the
profile's first start (a distribution can't ship plugins); this needs
`security.allow_lazy_installs`, which is on by default.

Releases: bump `version:` in `distribution.yaml`; merging to `main` tags
`v<version>`. Deployments pin that tag.
