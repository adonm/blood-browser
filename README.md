> **Moved to [`adonm/blood-web`](https://github.com/adonm/blood-web):** This package is now maintained inside the unified 10-package `blood-web` workspace at `pkg/browser`.
>
> ```sh
> blood pkg add github:adonm/blood-web@v0.7.3 --path pkg/browser
> ```

# blood-browser (`browser`)

Pure-[Blood](https://github.com/anomalyco/blood) (zero `unsafe`, zero FFI) embeddable headless web browser engine (`namespace browser`) uniting HTML5 parsing, CSS3 cascade & Color 4/5, block/flex/grid/table layout, ES2025 bytecode JavaScript execution, live DOM/CSSOM events & timers, DisplayList paint, RFC 6265bis cookies, forms, origin storage, and built-in document viewers.

## Features

- **Multi-Tab Headless Engine (`State`, `TabState`, `PipelineResult`)** — flat per-tab DOM arena + persistent ES2025 JS VM (`js.Vm`), navigation history, zoom, dark/light theme, timezone propagation, calibrated `FontMetricsSpec`, and configurable `user_agent` (`DEFAULT_USER_AGENT = "BloodBrowser/0.1 (Blood)"`).
- **Typed Capability Pipeline (`fetch_url`, `fetch_page`, `State.navigate`, `BrowserJsFetch`)** — all network, filesystem, and clock operations flow through explicit Blood effects (`needs { web_cap.Net, std.sys.Fs, std.sys.Clock }`) enforced by `web_cap.PermissionPolicy`.
- **Live Interactivity (`dispatch_dom_event`, `dispatch_dom_click_at`, `tick_active_tab`)** — dispatches user clicks, inline `on*` handlers, input events, `setTimeout`/`setInterval`, `requestAnimationFrame`, `MutationObserver`, Canvas 2D draw commands, and live `fetch()` without reparsing HTML.
- **Real-Web Resource Resolution (`realweb.blood`)** — `<base href>` resolution, HTML script execution ordering (`Immediate -> Async -> Defer/Module`) with `document.currentScript`, recursive CSS `@import` with cycle protection and `<link media>` filtering, `<meta http-equiv="refresh">`, `@font-face` URL resolution, and `<picture>` / `<source srcset>` / `<img srcset>` + `sizes` selection.
- **Host Extensibility** — clean hooks (`State.new_with_page`, `State.new_tab_with_page`, `State.navigate_with`, `fetch_url_with`, `State.relayout_active_with`, `State.builtin_suggestions`) let GUI shells plug in branded internal schemes (e.g. `myapp://...`) with zero coupling.
- **Built-in Document Viewers & Omnibox (`viewers.blood`)** — syntax-highlighted `view-source:` (via Blood's `syntax`), built-in PDF viewer (via Blood's `pdf`), clean error pages, and fuzzy omnibox autocomplete (via Blood's `fuzzy`).

## Installation

Add `browser` to your Blood package (targets Blood `v0.0.21`):

```sh
blood pkg add --name browser github:adonm/blood-browser@v0.1.0
```

Or declare it in `package.blood` (with transitive grants for `web_storage`'s `bsqlite` and `kv` backends):

```blood
Package {
    name: "app"
    caps: [.Clock, .Fs, .Stdio]
    deps: [
        Dep {
            name: "browser"
            source: .Git {
                url: "https://github.com/adonm/blood-browser.git"
                tag: "v0.1.0"
            }
            caps: [.Clock, .Fs, .Stdio]
        }
    ]
    grants: [
        Grant { via: ["browser", "web_storage"], caps: [.Clock, .Fs, .Stdio] }
        Grant { via: ["browser", "web_storage", "bsqlite"], caps: [.Clock, .Fs, .Stdio] }
        Grant { via: ["browser", "web_storage", "kv"], caps: [.Fs] }
    ]
}
```

## Quickstart

```blood
provide { web_cap.Net.Offline, std.sys.MemFs, std.sys.Clock.Fixed } {
    std.sys.write_text("index.html", """
        <html><head><title>Hello</title></head><body>
            <p id="msg">Before</p>
            <script>document.getElementById("msg").textContent = "After";</script>
        </body></html>
    """)?

    let state = browser.State.new(900.0, true)
    state.navigate("index.html", true)?
    let tab = state.tabs[state.active_tab]
    // tab.title == "Hello"
    // tab.doc.dump_text() contains "After"
    // tab.display_list.is_balanced() == true
}
```

## Public API (`namespace browser`)

| Category | Symbols |
|---|---|
| **State & Tabs** | `DEFAULT_USER_AGENT`, `BLANK_PAGE_HTML`, `TabId`, `TabState`, `PageMetrics`, `ResolvedFontFace`, `FetchedPage`, `Bookmark`, `OmniboxSuggestion`, `PipelineResult`, `State`, `State.new`, `State.new_with_page`, `State.new_tab`, `State.new_tab_with_page`, `State.close_tab`, `State.select_tab`, `State.toggle_theme`, `State.toggle_scripting`, `State.apply_settings`, `State.set_timezone`, `State.set_viewport_width` |
| **Navigation & Pipeline** | `resolve_omnibox`, `resolve_omnibox_with_settings`, `resolve_omnibox_with_scheme`, `fetch_url`, `fetch_url_with`, `fetch_page`, `fetch_page_with_media`, `fetch_page_with_internal`, `State.navigate`, `State.navigate_with`, `State.commit_page`, `State.commit_page_live`, `State.commit_fetched_page`, `State.commit_fetched_page_live`, `State.prepare_form_submission`, `State.submit_form`, `BrowserJsFetch`, `run_pipeline`, `run_pipeline_with_sheets`, `run_pipeline_with_resources`, `run_pipeline_live`, `run_pipeline_live_with_ua` |
| **Live Events & Timers** | `State.active_tab_has_pending_work`, `State.dispatch_dom_event`, `State.dispatch_dom_event_live`, `State.dispatch_dom_click_at`, `State.tick_active_tab`, `State.tick_active_tab_live`, `State.suggest_omnibox` |
| **Real-Web Helpers** | `MetaRefresh`, `ScriptPhase`, `PlannedScript`, `StylesheetLink`, `CssImportRule`, `ParsedCssImports`, `SrcsetCandidate`, `effective_base_url`, `parse_meta_refresh`, `parse_meta_refresh_content`, `plan_document_scripts`, `execute_planned_scripts`, `collect_matching_stylesheet_links`, `wrap_css_with_media`, `extract_css_imports`, `parse_srcset`, `eval_sizes_width`, `select_srcset_candidate`, `resolve_responsive_images` |
| **Viewers** | `error_page_html`, `render_view_source_html`, `render_pdf_viewer_html` |

## Development

```sh
blood pkg lock
blood pkg fetch
blood check --all-errors
blood lint browser
blood test
```

## License

Apache License 2.0 — see [LICENSE](LICENSE).
