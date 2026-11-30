# OpenUPM publishing guide (maintainers)

This folder holds one OpenUPM package-metadata YAML per Unity package in this monorepo. OpenUPM
keeps the authoritative copies in its own repository (`data/packages/`), so each YAML here is
submitted there by pull request. Maintainer documentation only; it is not shipped in any package.

Reference: [Adding a UPM package to OpenUPM](https://openupm.com/docs/adding-upm-package.html).

## Packages (16)

Base and addons:
- `com.refinery89.sdk.mediation-base`
- `com.refinery89.sdk.mediation-addon-google`
- `com.refinery89.sdk.mediation-addon-r89-base`
- `com.refinery89.sdk.mediation-addon-r89`

Adapters:
- `com.refinery89.sdk.adapters.gmaapplovin`
- `com.refinery89.sdk.adapters.gmadtexchange`
- `com.refinery89.sdk.adapters.gmainmobi`
- `com.refinery89.sdk.adapters.gmaironsource`
- `com.refinery89.sdk.adapters.gmaliftoff`
- `com.refinery89.sdk.adapters.gmameta`
- `com.refinery89.sdk.adapters.gmamoloco`
- `com.refinery89.sdk.adapters.gmatappx`
- `com.refinery89.sdk.adapters.gmaunity`
- `com.refinery89.sdk.adapters.gmapangle`
- `com.refinery89.sdk.adapters.gmapubmatic`
- `com.refinery89.sdk.adapters.gmamintegral`

The main SDK package (`com.refinery89.sdk.mediation`) is published from its own repository and is
not part of this monorepo.

## Versioning: synchronized

Every Unity package shares version `1.2.6`. Native Android and iOS dependency versions are set
per package in each `Editor/*Dependencies.xml` (see `.build/generate.ps1`).

With synchronized versioning, one Git tag builds all 16 packages. OpenUPM detects each
`package.json` in its subfolder and builds each under its own package name. The version parsed from
the tag must match the `version` field in `package.json`.

```bash
git tag v1.2.6
git push origin v1.2.6
```

Keep `gitTagPrefix: ''` in every YAML for this strategy.

### Alternative: per-package Unity versions

If packages ever need different Unity versions, use one tag per package and set `gitTagPrefix` in
that package's YAML. The prefix is a literal filter and is not stripped before version parsing. For
example, for `com.refinery89.sdk.adapters.gmaunity`:

```yaml
gitTagPrefix: 'com.refinery89.sdk.adapters.gmaunity/'
```

Then tag as `com.refinery89.sdk.adapters.gmaunity/1.2.7`.

## Release checklist

1. Run `powershell -ExecutionPolicy Bypass -File .build/generate.ps1` and commit the regenerated output.
2. Check the dates in the root and per-package `CHANGELOG.md` files, and the versions in `R89VersionsRef.md`
   (local-only file, ignored by git).
3. Test at least one package from a Git URL in a Unity project before submitting:
   `https://github.com/R89SDK/R89MediationAdapterModularUnity.git?path=Packages/<package-name>`
4. Push to `main` on `https://github.com/R89SDK/R89MediationAdapterModularUnity`.
5. Create and push the tag `v1.2.6`.

## Submission steps

1. For each package, submit its YAML to OpenUPM. The easiest path is the
   [package add form](https://openupm.com/packages/add/), which generates the YAML and opens a PR.
2. Use one of the PR title formats `Create <package-name>.yml` or
   `chore(data): new package <package-name>` so the PR can auto-merge.
3. Submit one package per PR. Submitting several YAMLs in one PR is allowed, but it is not merged
   automatically; a moderator reviews and merges it.
4. First-time GitHub contributors need moderator approval before CI runs (about 24 hours).
5. After the merge, OpenUPM discovers the tag and builds each package. Track progress at
   `https://openupm.com/packages/<package-name>`.

## Things to know

- OpenUPM requires at least one versioned Git tag, and a package should get a release at least
  once every 3 months or it can be removed.
- `hunter` in each YAML is set to `R89SDK`. OpenUPM expects the submitting GitHub username there;
  change it if you submit under a personal account.
- `topics` uses `utilities`. Pick only topics that describe the package, from
  https://github.com/openupm/openupm/blob/master/data/topics.yml (unrelated topics count as spam).
- `readme` points at each package's own README inside the monorepo
  (`main:Packages/<package-name>/README.md`).
