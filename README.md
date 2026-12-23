# ops-tui

Zero-FFI full-screen terminal operations dashboard built in pure [Lin](https://github.com/linlang-dev/lin) on top of `tui`, `sysinfo`, and `grove.http`.

> Showcase application — intentionally **not** submitted to the `linlang-dev/packages` index.

## Features

- **Elm Architecture** (`Model` / `Msg` / `Update` / `View`) with deterministic state transitions and zero real-terminal hijacking in tests.
- **Lin Cyan Editorial Design Tokens** (`#0EA5E9`, `#06B6D4`, `#10B981`, `#F59E0B`, `#F43F5E`, `#64748B`) with `MidnightDark`, `EditorialLight`, and full **`NO_COLOR`** monochrome fallback.
- **3 Tab Views**:
  1. **Overview**: CPU/Load and Memory `Gauge` cards, Host & Uptime summary, and Process & Health counts powered by `sysinfo.SystemSnapshot` (`NativeSysInfoProvider` or `MockSysInfoProvider`).
  2. **Endpoints**: Service health status `TableWidget` driven by a bounded `grove.http` probe (`followRedirects: false`, strict `http://`/`https://` URL validation rejecting CRLF/control bytes/userinfo/backslashes) or injectable `MockProbe`.
  3. **Logs**: Bounded ring-buffer event stream rendered with `ListWidget` featuring CJK width awareness and ESC/OSC/BEL sanitization.
- **Keyboard Controls** via `tui.ParseInputEvents`:
  - `1` / `2` / `3`, `Tab`, `Shift+Tab` (`BackTab`): switch tabs
  - `Up` / `Down` / `k` / `j`: scroll selection
  - `r`: refresh counter / trigger
  - `q` / `Ctrl+C`: quit
- **Headless Double-Buffered Rendering**: `tui.ScreenBuffer` + `DiffAnsi` + `tui.MockTerminal` (empty ANSI diff on unchanged frames).
- **100% Pure Lin**: zero `std.ffi`, zero `core.ffi`, zero `@Extern`, zero `@Link`, zero `unsafe`, zero subprocesses.

## Quick Start

```lin
import ops_tui
import sysinfo
import tui

fun RunSample() {
	let targets = [
		ops_tui.EndpointTarget{ name: "api"; url: "https://api.example.com/healthz" }
	]
	let theme = ops_tui.OpsTheme.ForNoColor(tui.EnvNoColor())
	var model = match ops_tui.InitModel(targets, theme, 80, 24) {
		.Ok(m) => m
		.Err(_) => return
	}
	model = ops_tui.RefreshMetrics(model, sysinfo.NativeSysInfoProvider.New(), 1000)

	let renderer = match tui.FrameRenderer.New(80, 24, theme.noColor) {
		.Ok(r) => r
		.Err(_) => return
	}
	let term = match tui.MockTerminal.New(80, 24) {
		.Ok(t) => t
		.Err(_) => return
	}
	_ = ops_tui.RenderHeadlessFrame(model, renderer, term)
}
```

## Verification

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
```

## Known Limitations

- **Showcase library surface**: `src/` intentionally omits `pub fun Main()` and does not switch the host terminal into raw mode (`stty` / Win32 console FFI are disallowed in pure-Lin showcase code).
- **Host metrics on macOS / Windows**: `sysinfo@0.1.0` reads real `/proc/*` metrics on Linux and gracefully returns zeroed unavailable counters on macOS / Windows without spawning external commands.
- **No automatic redirect following**: `GroveHttpProbe` intentionally sets `followRedirects: false` so `3xx` responses surface as `WARN` rather than silently probing untrusted redirect targets.
- **CI race testing**: `--race` executes on `ubuntu-latest` (`Lin 0.20.2`); `windows-latest` runs format, check, and standard verbose tests without Xvfb or GUI dependencies.

## License

Apache-2.0 — see [LICENSE](LICENSE).
