# Trogon Diagnostics

Measure frame timings, renderer counters and runtime allocations in a Trogon app. The plugin also records hitches, watches for hangs and writes crash reports.

## Read completed frames

This headless program uses Go 1.27 and a two-frame history. Register the plugin when creating the app and read its `perf.Source` after startup.

```go
package main

import (
	"context"
	"fmt"

	"github.com/trogonengine/core"
	"github.com/trogonengine/core/contracts/perf"
	"github.com/trogonengine/diagnostics"
)

func main() {
	diag := diagnostics.New(diagnostics.Config{Dir: "reports", RingFrames: 2})
	app := core.NewApp(diag)
	if err := app.Start(); err != nil {
		panic(err)
	}
	defer app.Shutdown()
	defer diag.ReportPanic()

	driver := core.ManualDriver{Frames: 4}
	if err := driver.Drive(context.Background(), app); err != nil {
		panic(err)
	}
	src, ok := app.Resource[perf.Source]()
	if !ok {
		panic("missing diagnostics source")
	}
	fmt.Println(src.Stats().Frames, "completed")
	for _, frame := range src.Frames(nil) {
		fmt.Println("frame", frame.Frame)
	}
}
```

The program prints `3 completed`, then `frame 2` and `frame 3`. An update closes the previous frame, including any redraws. The fourth frame is still open. `Stats().Frames` counts every completed frame, while `Stats().Recent` covers only the retained history (300 frames by default). `Frames(dst)` appends a copy to `dst`, oldest first. [The snapshot test](source_test.go) checks that earlier copies survive when the history wraps.

## Interpret a slow frame

- `Period` includes time between updates. Hitch detection compares `Update + Draw` to `HitchThreshold`, which defaults to twice the frame budget. A frame that changes app state is exempt. A negative threshold disables detection.
- `Stats().Hitches` counts slow frames even when the writer is busy or the report limit or cooldown suppresses a file. Check `LastHitchReport` for the latest saved JSON. Enable `FlightTrace` to include an execution trace when available.
- The watchdog checks individual update and draw halves. `HangLimit` defaults to five seconds. A negative value disables the watchdog. Enable `StallLimit` only for a host that continuously drives frames, since it also checks the gaps between halves.

Reports go to `Config.Dir`, which defaults to `god3-diag` in the system temporary directory. Defer [`ReportPanic`](crash.go) directly on the goroutine running the frame loop. It writes a report and rethrows the panic. `FatalOutput` separately enables process-wide runtime crash output.

## Test

Run the full suite, including a subprocess that deliberately panics to verify crash reporting.

```sh
GOWORK=off CGO_ENABLED=0 go test ./...
```

## Releases

This module has its own [version](VERSION). A release tag must match that file. The [SDK](https://github.com/TrogonEngine/trogon) tests compatible updates before adopting them. Use the exact version selected in the SDK's go.mod to reproduce a game build.

[Changelog](CHANGELOG.md) · [Release policy](https://github.com/TrogonEngine/trogon/blob/main/docs/versions.md)
