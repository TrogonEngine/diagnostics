# Trogon Diagnostics

Find out why a frame was slow. This plugin times every frame, saves a trace when one hitches, notices when the game hangs and writes crash reports.

[Documentation](https://trogonengine.github.io/docs/diagnostics/) · [All modules](https://trogonengine.github.io/docs/#modules) · [Changelog](CHANGELOG.md)

## Install

```sh
go get github.com/trogonengine/diagnostics@latest
```

Needs Go 1.27 or later.

## Add it to a game

```go
package main

import (
	"fmt"
	"log"
	"time"

	"github.com/trogonengine/core"
	"github.com/trogonengine/core/contracts/perf"
	"github.com/trogonengine/diagnostics"
)

func main() {
	app := core.NewApp(diagnostics.New(diagnostics.Config{Dir: "reports"}))
	if err := app.Start(); err != nil {
		log.Fatal(err)
	}
	defer app.Shutdown()
	for range 3 {
		if err := app.Frame(time.Second / 60); err != nil {
			log.Fatal(err)
		}
	}
	source, _ := app.Resource[perf.Source]()
	fmt.Println(len(source.Frames(nil)), "frames recorded")
}
```

A frame closes when the next update begins, so three frames give two records. `Stats()` returns totals and `Frames(nil)` the recent frames, oldest first.

## Reports

`Config.Dir` chooses where reports go. `HitchThreshold` sets how slow a frame must be to save one, and `HangLimit` how long a frame may run before the watchdog reports it. Sending fatal runtime output to a report is opt-in and applies to the whole process.

## Test

```sh
GOWORK=off CGO_ENABLED=0 go test ./...
```

One test starts a process that panics on purpose, to check the crash report.

## Releases and license

Trogon is before 1.0, so a release can change an API or a file format in place. Each module has its own [version](VERSION) and tag. The [SDK](https://github.com/TrogonEngine/trogon) tests updates before it adopts them. See the [release policy](https://github.com/TrogonEngine/trogon/blob/main/docs/versions.md).

No license has been chosen for this module yet.
