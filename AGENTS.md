# AGENTS.md

## What this is
A fork of the upstream `SmartThingsCommunity/SmartThingsPublic` repository: Groovy
SmartApps and Device Type Handlers for the classic SmartThings (Groovy IDE)
platform. The fork has no local commits. `master` matches upstream as of
2017-09-27, and the many `MSA-*`, `DVCSMP-*` etc. remote branches are upstream's,
not ours. The Groovy platform it targets has since been retired by SmartThings.

## Layout
- `devicetypes/<namespace>/<name>.src/<name>.groovy`: device handlers.
- `smartapps/<namespace>/<name>.src/<name>.groovy`: SmartApps.
- Some `.src` folders also hold a `README.md` and an upstream `.st-ignore` marker.

## Build / verify
- `build.gradle` and `circle.yml` are upstream CI files. Compiling
  (`./gradlew compileSmartappsGroovy compileDevicetypesGroovy`) needs
  SmartThings' private Artifactory credentials, so it is not expected to work
  here. There are no tests. Don't claim a build or test passed unless you
  actually ran it.

## Rules
- Treat upstream files as read-only reference. Don't restructure, reformat or
  mass-edit them.
- If a local change is ever needed, keep it minimal and in its own branch and PR
  against `master` of this fork. Never push directly to `master`, and never open
  PRs against the upstream repository.
- Don't touch upstream CI or deploy config (`circle.yml`, the deploy tasks in
  `build.gradle`).
- Public repository: never commit secrets, tokens, credentials or personal data.
