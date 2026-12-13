# Trogon Diagnostics

Measure frame timings, renderer counters and runtime allocations in a Trogon app. The plugin also records hitches, detects stalls and writes crash reports.

Register `diagnostics.New(diagnostics.Config{})` with `core.NewApp`. After startup, retrieve `app.Resource[perf.Source]()` using `github.com/trogonengine/core/contracts/perf`. Call `Stats()` for totals and `Frames(nil)` for a snapshot of completed frames, oldest first. A frame closes when the next update begins.

[The headless test](source_test.go) uses a two-frame history and a manual clock driver to check that prior snapshots survive ring wrap. Set `Config.Dir` to choose where reports go. Fatal runtime output is opt-in and process-wide.

Run the full suite, including a subprocess that deliberately panics to verify crash reporting.

```sh
GOWORK=off CGO_ENABLED=0 go test ./...
```

## Releases

This module has its own [version](VERSION). A release tag must match that file. The [SDK](https://github.com/TrogonEngine/trogon) tests compatible updates before adopting them. Use the exact version selected in the SDK's go.mod to reproduce a game build.

[Changelog](CHANGELOG.md) · [Release policy](https://github.com/TrogonEngine/trogon/blob/main/docs/versions.md)
