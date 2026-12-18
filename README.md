# Trogon Diagnostics

Measure frame times, investigate stalls and collect crash reports from a running game.

Add the plugin to a Go module with Go 1.27 or later.

```sh
go get github.com/trogonengine/diagnostics@latest
```

Pass `diagnostics.New(diagnostics.Config{Dir: "reports"})` to `core.NewApp`. After startup, read `perf.Source` for frame timings and hitch counts.

[Run the four-frame example](GETTING_STARTED.md#add-it-to-a-game) · [Engine modules](https://trogonengine.github.io/docs/modules/) · [Changelog](https://trogonengine.github.io/docs/changelogs/diagnostics/)
