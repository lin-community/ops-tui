# ops-tui

基于纯 [Lin](https://github.com/linlang-dev/lin) 构建的零 FFI 全屏运维终端监控看板，整合 `tui`、`sysinfo` 与 `grove.http`。

> 本文档为 showcase 示例应用，**不提交**至 `linlang-dev/packages` 官方索引。

## 核心特性

- **Elm 架构循环**：`Model` / `Msg` / `Update` / `View` 清晰解耦，状态转移确定可测，测试全程无需接管真实终端。
- **Lin 蓝青极简设计规范（Lin Cyan Editorial）**：内置 `#0EA5E9`、`#06B6D4`、`#10B981`、`#F59E0B`、`#F43F5E`、`#64748B` 语义色阶，提供 `MidnightDark`、`EditorialLight` 与完整 **`NO_COLOR`** 纯文本降级模式。
- **三大视图 Tab**：
  1. **Overview（总览）**：基于 `sysinfo.SystemSnapshot`（支持 `NativeSysInfoProvider` 与 `MockSysInfoProvider`）渲染 CPU/Load、Memory `Gauge` 进度卡片及主机/进程健康摘要。
  2. **Endpoints（端点探针）**：基于 `TableWidget` 展示 HTTP 健康检查状态，内置受限 `grove.http` 探针（默认 `followRedirects: false`、严格校验 `http://`/`https://`、拒绝 CRLF/控制字符/userinfo/反斜杠），支持注入 `MockProbe` 用于无头 CI。
  3. **Logs（事件日志）**：基于有界环形缓冲区 `LogRing` 与 `ListWidget` 展示事件流，自动过滤 ESC/OSC/BEL 注入序列并保持 CJK 双宽字符对齐。
- **键盘交互**（`tui.ParseInputEvents`）：
  - `1` / `2` / `3`、`Tab`、`Shift+Tab`（`BackTab`）：切换视图
  - `Up` / `Down` / `k` / `j`：上下滚动选中行
  - `r`：触发刷新计数
  - `q` / `Ctrl+C`：退出
- **无头双缓冲差异渲染**：通过 `tui.ScreenBuffer` + `DiffAnsi` + `tui.MockTerminal` 输出最小 ANSI 增量（画面未变化时输出为空串）。
- **100% 纯 Lin**：零 `std.ffi`、零 `core.ffi`、零 `@Extern`、零 `@Link`、零 `unsafe`、零子进程。

## 快速上手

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

## 本地校验

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
```

## 已知限制（Known Limitations）

- **纯库展示形态**：`src/` 目录不定义 `pub fun Main()`，亦不通过 `stty` 或控制台 FFI 劫持宿主终端进入 raw mode。
- **非 Linux 主机指标**：`sysinfo@0.1.0` 在 Linux 下读取真实 `/proc/*` 指标；在 macOS / Windows 下不执行外部命令，不可用计数器诚实返回 `0`。
- **禁用重定向跟随**：`GroveHttpProbe` 默认设置 `followRedirects: false`，遇到 `3xx` 响应会直接标记为 `WARN` 而不盲目访问未知跳转目标。
- **CI 覆盖范围**：`ubuntu-latest` 与 `windows-latest`（`Lin 0.20.2`）均执行格式、类型检查与 `-v` 单测；`--race` 数据竞争检测在 Linux CI 运行，无需 Xvfb 或图形环境。

## 许可证

Apache-2.0 — 详见 [LICENSE](LICENSE)。
