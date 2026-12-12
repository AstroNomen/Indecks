# Shared Codebase & Cross-Platform Modifications Reference

This document tracks all modifications made to shared code, cross-platform modules, and UI definitions during the Windows Fluent & Metro UI adaptation (Phase 4). It is written specifically for agents and engineers working on the macOS build to ensure cross-platform parity, prevent regressions, and facilitate seamless debugging.

---

## 1. Overview of Key Changes

| Module / File | Area Changed | Windows Purpose | Potential Impact on macOS | macOS Verification / Parity Notes |
|---|---|---|---|---|
| `src/state.rs` | `save_current_config()` | Added `if cfg!(test) { return; }` to prevent unit tests from polluting user config | None (strictly positive) | Unit tests run in CI/dev on macOS will no longer overwrite `~/Library/Application Support/lx-index/config.yaml`. |
| `src/state.rs` | `remove_vault()` | Case-insensitive & normalized path matching; resets `vault_path = None`, clears library, and resets filters when 0 vaults remain | Behavioral improvement | When deleting the last vault on macOS, the app will cleanly reset to the empty placeholder state rather than leaving stale data in memory. |
| `src/state.rs` | Selection & Filter Toggles | Deselection support for active item, star filters, and perspectives | UI UX enhancement | Deselecting an item now clears `selected_id` and emits clean idle inspector state across platforms. |
| `src/ops.rs` | `choose_vault_folder()` | Added `#[cfg(target_os = "windows")]` branch using `rfd::FileDialog` | Zero impact on macOS | macOS path continues using `osascript -e 'POSIX path of (choose folder ...)'` under `#[cfg(target_os = "macos")]`. |
| `src/ops.rs` | Windows Subclassing | Native Win32 window message handling (`WM_NCCALCSIZE`, `WM_NCHITTEST`, `WM_MOUSEACTIVATE`) for borderless resize and Aero Snap | Zero impact on macOS | Gated strictly behind `#[cfg(target_os = "windows")]`. macOS window decorations / vibrancy remain untouched. |
| `src/main.rs` | Inspector & UI Synchronization | Reset inspector state to empty idle view when `has_selection` is false; terminology updates ("领域", "文献状态") | Parity update | Ensure macOS localization strings match ("Domain"/"Field" and "Literature Status"). |
| `build.rs` | Target OS UI Selection | Compiles `ui/appwindow_windows.slint` on Windows and `ui/appwindow.slint` on macOS/Linux | Decoupled UI architecture | macOS compiles its genuine native HUD UI (`ui/appwindow.slint`) with zero interference from Windows Metro styles. |
| `ui/appwindow.slint` | Restored macOS Design | Restored byte-for-byte to the original macOS HUD layout from `origin/main` | Complete macOS preservation | macOS traffic lights, horizontal HUD status cards, and layout are 100% restored and protected. |
| `ui/appwindow_windows.slint` | Windows 8 Metro UI | Decoupled standalone Windows UI: 3-column continuous layout, bottom app bar, vertical pivot typography, flyout search | Zero impact on macOS | Isolated entirely to Windows builds. |
| `src/main.rs` | Windows UI Property Gating | All Windows-specific UI calls (`set_search_expanded`, `on_window_drag`, `set_window_no_frame`) guarded by `#[cfg(target_os = "windows")]` | Clean macOS compilation | macOS binary builds without referencing Windows-only UI properties. |
| `assets/` | Windows Fluent Icon & App Icon | Added `lx-index-fluent.svg`, `icon_256.png`, and `app_icon.ico` | Zero impact on macOS | macOS `assets/AppIcon.icns` was completely untouched. |

---

## 2. Detailed Technical Breakdown by File

### 2.1 `src/state.rs`

#### A. Guard Test Config Pollution
```rust
pub fn save_current_config(&self) {
    if cfg!(test) {
        return;
    }
    // ...
}
```
- **Reason**: Unit tests (such as `test_app_state_filtering_and_mutation`) invoke `load_vault()` and `rename_vault()`. Previously, this immediately wrote test vault paths and dummy names (e.g., `"My Custom Photonics Vault"`) into the developer's live OS configuration file (`dirs::config_dir()`).
- **macOS Action**: None required. This safeguards macOS developer environments as well.

#### B. 0-Vault Management in `remove_vault()`
```rust
pub fn remove_vault(&mut self, path: &str) -> bool {
    let target_path = PathBuf::from(path);
    let target_canonical = target_path.canonicalize().unwrap_or_else(|_| target_path.clone());
    
    // Matched case-insensitively and canonically
    self.registered_vaults.retain(|v| { ... });

    // When no vaults remain, cleanly reset state:
    if self.registered_vaults.is_empty() {
        self.vault_path = None;
        self.library = LibraryScanResult::default();
        self.active_perspective = "all".to_string();
        self.active_field = None;
        self.active_project = None;
        self.filter_stars.clear();
        self.selected_id = None;
        self.save_current_config();
        return true;
    }
    // ...
}
```
- **Reason**: Previously, removing all managed vault folders left the in-memory library loaded with the previous vault's literature items.
- **macOS Impact**: Positive. Removing all vaults now gracefully returns the app to the empty "Select or add library" placeholder screen on macOS.

#### C. Toggle and Deselection Behavior
- Clicking the active perspective deselects it or returns to `"all"`.
- Clicking the currently selected literature item in the middle list deselects it, transitioning `selected_id` to `None`.
- Star filters can be toggled on and off cleanly.

---

### 2.2 `src/ops.rs`

#### Platform-Segregated File Dialogs
```rust
#[cfg(target_os = "macos")]
pub fn choose_vault_folder() -> Result<Option<PathBuf>, Box<dyn Error>> {
    let script = "POSIX path of (choose folder with prompt \"Select lx-Index Vault Directory\")";
    let output = Command::new("osascript")
        .args(["-e", script])
        .output()?;
    // ...
}

#[cfg(target_os = "windows")]
pub fn choose_vault_folder() -> Result<Option<PathBuf>, Box<dyn Error>> {
    let dialog = rfd::FileDialog::new().set_title("Select lx-Index Vault Directory");
    Ok(dialog.pick_folder())
}
```
- **Reason**: On Windows, executing `powershell` or legacy file dialogs spawned console flashes and suffered from DPI scaling artifacts. Using `rfd` provides a native, modern Windows folder picker.
- **macOS Impact**: None. The macOS `osascript` implementation is preserved verbatim under `#[cfg(target_os = "macos")]`.
- **Note for macOS Agent**: If you wish to migrate macOS away from `osascript` in the future, `rfd::FileDialog` works natively on macOS (via Cocoa `NSOpenPanel`), but the existing `osascript` implementation remains tested and functional.

#### Platform-Segregated Window Framing & Subclassing
- Windows custom frameless styling required Win32 message interception (`WM_NCCALCSIZE`, `WM_NCHITTEST`, `WM_MOUSEACTIVATE`, `WM_SIZE`) in `ops.rs`.
- **Maximized Window Border Elimination**: In `WM_NCCALCSIZE`, instead of delegating to the default window procedure (which produces a 1px white caption border and transparent side gaps on Windows 10/11), the client area is directly mapped to the monitor's work area via `MonitorFromWindow` + `GetMonitorInfoW` (`rgrc[0] = mi.rcWork; return 0;`).
- **Dynamic DWM Frame Toggling**: In `WM_SIZE`, when maximized (`IsZoomed != 0`), DWM margins are set to `{0, 0, 0, 0}` to prevent frame drawing; when restored, margins return to `{1, 1, 1, 1}` to restore subtle drop shadows.
- All Windows subclass functions are enclosed strictly in `#[cfg(target_os = "windows")]`.
- On macOS, standard window controls and `NSWindow` vibrancy styles remain uninhibited.

---

### 2.3 `src/main.rs`

#### A. Idle Inspector View Synchronization
When `selected_id` is `None` (either at startup or when deselecting an item), `sync_ui()` clears all inspector fields:
- `has_selection = false`
- `inspector_id = ""`
- `inspector_title = ""`
- `inspector_authors = ""`
- `inspector_year = 0`
- `inspector_projects = []`
- `inspector_tags = []`
- `inspector_has_pdf = false`
- `inspector_has_note = false`

#### B. Placeholder String Refinement
When no vault is open:
- Chinese: `"在左下角选择或添加文献库"`
- English: `"Select or add a library in bottom-left"`
Clarifies that the vault cannot be clicked directly in the top header and instructs users where to add one.

#### C. Terminology Refinement
- "学科" -> "领域" ("Domain" / "Field")
- "文献视角" -> "文献状态" ("Literature Status")
Please verify that macOS UI labels conform to these terms.

---

### 2.4 UI Architecture Decoupling: macOS vs Windows

The UI architecture has been cleanly decoupled to ensure that Windows 8 Metro design enhancements do not interfere with macOS designs:

1. **macOS UI (`ui/appwindow.slint` and `ui/appwindow_macos.slint`)**:
   - Restored directly from `origin/main` without modification.
   - Preserves Apple HIG standards, horizontal HUD cards, top status header, and unified macOS traffic lights.

2. **Windows Metro UI (`ui/appwindow_windows.slint`)**:
   - Continuous 3-column Metro layout without horizontal dividers.
   - Left column Metro Pivot layout (vertical Panorama/Pivot typography with bold active state).
   - Middle column: Metro bottom App Bar with circular icons, label subtitles, flyout search with animated expansion, and auto-dismiss click backdrop.
   - Settings modal with Panorama sliding animations, Windows 11 Fluent 3D logo, and version display (`v0.6.0`).

3. **Build-Time Dispatch (`build.rs`)**:
   ```rust
   #[cfg(target_os = "windows")]
   let ui_file = "ui/appwindow_windows.slint";

   #[cfg(not(target_os = "windows"))]
   let ui_file = "ui/appwindow.slint";

   slint_build::compile(ui_file).expect("Slint build failed");
   ```
   Compiles the corresponding native UI definition per target OS, avoiding any cross-platform styling regressions.

---

## 3. macOS Parity Checklist & Regression Tests

When building or reviewing the macOS target, check the following:

1. **Compilation**:
   ```bash
   cargo check
   cargo test
   ```
   Ensure all 9 unit tests pass and `cargo test` does NOT overwrite `~/Library/Application Support/lx-index/config.yaml`.

2. **Empty Startup Experience**:
   - Delete `~/Library/Application Support/lx-index/config.yaml` or run with an empty configuration.
   - Verify that the app launches with 0 vaults, shows `"Select or add a library in bottom-left"`, and displays an empty document table.

3. **Vault Deletion**:
   - Add a test vault, then remove it in Settings -> Vaults.
   - Verify that upon removing all vaults, the app returns to the clean 0-vault placeholder without retaining cached items in memory.

4. **Folder Picker**:
   - Click "Add Vault" in the bottom-left App Bar.
   - Verify that macOS displays the native Cocoa folder picker sheet without errors.

5. **List Deselection**:
   - Click a literature row in the middle list (inspector populates).
   - Click the same row again: verify the selection clears and the right inspector returns to its idle placeholder state.

---

## 4. Phase 5: macOS True 3-Column UI & Native System Integration (v0.8.0)

This section documents the macOS platform-specific UI refinements and shared codebase coordination introduced in v0.8.0.

### 4.1 Cross-Platform Version Synchronization
- **Issue**: Previously, version numbers were hardcoded independently in `ui/appwindow_macos.slint` (`"v0.5.0 Beta"`) and `ui/appwindow_windows.slint` (`"v0.6.0"`), causing settings modal version desynchronization when bumping versions in `Cargo.toml`.
- **Solution**:
  - Declared `in-out property <string> app-version: "v0.8.0";` in `AppWindow` across all Slint definitions (`appwindow_macos.slint`, `appwindow.slint`, `appwindow_windows.slint`).
  - In `sync_ui()` (`src/main.rs`), dynamically bind `ui.set_app_version(format!("v{}", env!("CARGO_PKG_VERSION")).into());`.
  - Settings About tabs on both macOS and Windows now reference `root.app-version` dynamically. Any version update in `Cargo.toml` is automatically propagated to both platforms without manual edits.

### 4.2 UI Architecture Decoupling (`build.rs`)
- Explicit target dispatch configured in `build.rs`:
  ```rust
  #[cfg(target_os = "windows")]
  let ui_file = "ui/appwindow_windows.slint";

  #[cfg(target_os = "macos")]
  let ui_file = "ui/appwindow_macos.slint";

  #[cfg(not(any(target_os = "windows", target_os = "macos")))]
  let ui_file = "ui/appwindow.slint";
  ```
- Isolates macOS-specific UI definitions (`ui/appwindow_macos.slint`) from Windows Metro styles (`ui/appwindow_windows.slint`) and fallback desktop builds (`ui/appwindow.slint`), ensuring clean separation of design languages.

### 4.3 macOS True 3-Column Continuous Layout
- **Top Bar Elimination**: Removed the overarching horizontal top header with distinct crust background (`root.theme.crust`) and top horizontal divider. All 3 columns now run continuously from top to bottom:
  - **Left Sidebar** (`root.theme.mantle`):
    - Top: macOS traffic lights clearance (`padding-left: 92px`) + literary brand logo (`lx Index`).
    - Middle: Scrollable navigation tree for perspectives, domains, and projects.
    - Seamless Layout: Removed all internal horizontal dividers (between brand header, navigation list, and bottom controls), achieving a completely unified, seamless column.
    - Bottom: App control bar containing Vault selector button & Reload button on the bottom-left corner, and Settings gear button on the bottom-right corner (adjacent to the divider with the middle column). Button designs remain identical to existing specifications.
  - **Middle Column** (`root.theme.base`):
    - Top: Unified 52px search HUD bar with search input, star filter dropdown, and reset button.
    - Middle: Literature card list.
    - Bottom: Document count status bar (`root.status-bar-text`, e.g., `"显示 12 篇文献 • 共 12 篇"`).
  - **Right Column** (`root.theme.mantle`):
    - Continuous inspector pane with metadata, actions, and note stubs.

### 4.4 Search Input Focus & Blur Restoration
- **Problem**: When the search input in the middle column lost user focus, it remained in the active state with a mauve highlight border and blinking cursor due to Slint's default focus retention on non-focusable click targets.
- **Solution**:
  - Introduced `dummy-focus := FocusScope {}` in `AppWindow`.
  - Bound `dummy-focus.focus()` to search input Enter (`accepted`), clear button (`xmark`), list card selection (`card-touch`), sidebar category items, star filter popover, and middle pane background clicks.
  - Calling `dummy-focus.focus()` immediately resets `search-input.has-focus` to `false`, restoring the search box to its dormant border and appearance.

### 4.5 Native macOS System Menu Bar & Comprehensive Window Control Operations
- **Problem**: macOS running headless binaries or Slint windows lacks system-level window control menus in the system menu bar, missing native macOS window management (Fill, Center, Tiling / Half & Quarter split screens). Furthermore, menu items could become disabled or disappear when windows were minimized and reopened due to AppKit `setWindowsMenu` lifecycle resets and default menu auto-enable validation.
- **Solution**:
  - Implemented `setup_macos_menu_bar(lang: &str)` in `src/vibrancy.rs` using Cocoa / Objective-C runtime:
    - **App Menu** (`lx-Index`): About, Hide (`Cmd+H`), Hide Others (`Opt+Cmd+H`), Show All, Quit (`Cmd+Q`).
    - **Edit Menu** (`编辑` / `Edit`): Undo (`Cmd+Z`), Redo (`Cmd+Shift+Z`), Cut (`Cmd+X`), Copy (`Cmd+C`), Paste (`Cmd+V`), Select All (`Cmd+A`).
    - **Window Menu** (`窗口` / `Window`):
      - 最小化 / Minimize (`performMiniaturize:`, `Cmd+M`)
      - 缩放 / Zoom (`performZoom:`)
      - 填充屏幕 / Fill (`lxFill:` - smooth animation to active screen's `visibleFrame`)
      - 居中窗口 / Center (`lxCenter:` - repositions active window to screen center)
      - 移动与调整大小 / Move & Resize (Submenu):
        - 平铺到屏幕左侧 / Left (`lxLeft:`)
        - 平铺到屏幕右侧 / Right (`lxRight:`)
        - 平铺到屏幕上方 / Top (`lxTop:`)
        - 平铺到屏幕下方 / Bottom (`lxBottom:`)
        - 左上分屏 / Top Left (`lxTopLeft:`)
        - 右上分屏 / Top Right (`lxTopRight:`)
        - 左下分屏 / Bottom Left (`lxBottomLeft:`)
        - 右下分屏 / Bottom Right (`lxBottomRight:`)
      - 进入全屏幕 / Toggle Full Screen (`toggleFullScreen:`, `Ctrl+Cmd+F`)
      - 关闭窗口 / Close Window (`performClose:`, `Cmd+W`)
      - 前置全部窗口 / Bring All to Front (`arrangeInFront:`)
  - Registered dynamic Objective-C class `LxWindowActionHandler` to dispatch window sizing and positioning math with Cocoa `visibleFrame` and animated frame transitions.
  - Implemented `validateMenuItem:` returning `true` and disabled `autoenablesItems` to ensure all menu items remain permanently active and never get grayed out when minimizing or changing focus.
  - Automatically de-miniaturizes the window (`deminiaturize:`) if any window command is executed while minimized.
  - Updated `scripts/package_macos.sh` to configure `CFBundleDevelopmentRegion = zh_CN` and `CFBundleLocalizations = [zh_CN, en]` in `Info.plist`.
  - Fully internationalized (authentic Apple native Chinese & English) and updated dynamically on language switch in settings.

### 4.6 Bug Fix: Projects & Tags Parameter Addition in Inspector
- **Problem**: The project and tag input boxes in the right inspector were unclickable and could not receive text input.
- **Root Cause**: `TextInput` was placed inside an unconstrained `HorizontalLayout` with `alignment: center`. With an empty initial text (`""`), the layout engine collapsed the `TextInput` preferred width to 0px, causing all mouse clicks to hit the unhandled parent `Rectangle`.
- **Solution**:
  - Removed `alignment: center` and sized `TextInput` explicitly to `x: 8px; y: 0; width: parent.width - 16px; height: parent.height;` inside a `horizontal-stretch: 1;` container.
  - Added active focus border highlighting (`mauve` on macOS, `accent` on Windows).
  - Allowed both Enter key and `+ Add` button to commit projects and tags directly into paper frontmatter.

### 4.7 UI Refinements & Micro-Interactions (Phase 5 Polish)
- **Search Box Full-Area Activation**: Added a transparent `TouchArea` to the search input container and gave `TextInput` `horizontal-stretch: 1;`, allowing clicks anywhere inside the search box bounds to focus the input.
- **Font Descender Clipping Fix**: Prevented CJK/Latin font descender cutoff (letters `g`, `y`, `p`) in the Theme settings tab by assigning explicit `height: 20px; vertical-alignment: center;` to theme title elements and expanding card height to `58px`.
- **Tag vs. Project Color Differentiation**: Differentiated projects (`teal`, 汉玉青绿 with target icon) from tags (`peach`, 陶土赭石 with `#` prefix) across both the middle document list and the right inspector.
- **Inspector Tag Cloud Wrapping (`FlexboxLayout`)**: Converted single-column vertical tag lists into dynamic horizontal wrapping tag clouds (`FlexboxLayout { flex-wrap: wrap; spacing: 6px; }`).
- **TagChip Delete Cross Alignment**: Replaced text glyphs (`"×"`) with symmetric vector icons (`icons/xmark.svg`) and locked outer circular badges to vertical center (`y: (parent.height - self.height) / 2;`), achieving pixel-perfect alignment with tag text.
- **Uncatalogued PDF Prompt Banner Overflow Fix**: Restructured the uncatalogued document banner from a single unconstrained horizontal row to a 2-row `VerticalLayout` (Row 1: Title and `HudButton` aligned with `space-between`; Row 2: description text with `wrap: word-wrap;`). Removed the hardcoded `height: 60px;` to let the container dynamically size according to text wrapping, completely preventing the "新建伴生笔记" button from overflowing the inspector pane boundary.
- **Middle Column Ingestion Banner Relocation**: Moved the uncatalogued PDF ingestion banner in the middle pane from the top of the column to directly below the Search HUD Bar and star filter row (separated by a 1px border divider), aligning with the Windows layout hierarchy and keeping the search & filter bar anchored at the top of the middle column. Corrected the star rating dropdown popover `y` offset to a fixed `50px`.
- **Concentric Tall Titlebar & Native Apple Fullscreen Architecture**:
  - **Windowed Mode**: Configured `NSWindowToolbarStyleUnified (3)` and attached a transparent `NSToolbar` (with `showsBaselineSeparator = false`), natively placing the traffic lights at (19.5pt, 18~20pt) from top-left, forming an exact concentric circle with macOS window's 18~20pt corner radius (matching Safari, Finder, and System Settings). Left brand logo maintains a clean, static `padding-left: 92px` reserve spacing. Window title is hidden (`NSWindowTitleHidden`) so custom Slint branding is unobstructed.
  - **Compact Fullscreen Titlebar (`NSWindowToolbarStyleUnifiedCompact`)**: When entering fullscreen, dynamically toggles `toolbarStyle` to `NSWindowToolbarStyleUnifiedCompact (4)`, `titleVisibility: NSWindowTitleVisible (0)`, and `titlebarAppearsTransparent: false`. macOS natively renders a sleek, compact (~28–38pt) drop-down titlebar with centered app title `"lx Index"` on native frosted material (matching Apple native apps like Notes and Pages) rather than an oversized 52pt header.
  - **Zero-Jump Direct Fullscreen Exit**: Because the toolbar geometry was never artificially collapsed or detached, AppKit's CoreAnimation transition engine animates directly from the fullscreen state back to the windowed state without any secondary resizing pass. The traffic lights appear directly in their concentric 52pt tall titlebar position without any jump or flash. Both `NSWindowWillExitFullScreenNotification` and `NSWindowDidExitFullScreenNotification` restore `titleVisibility = NSWindowTitleHidden`, `titlebarAppearsTransparent = true`, and re-activate `NSWindowToolbarStyleUnified (3)`.
  - **Presentation Options**: Window delegate injects `window:willUseFullScreenPresentationOptions:` returning `NSApplicationPresentationAutoHideToolbar | NSApplicationPresentationAutoHideMenuBar | NSApplicationPresentationFullScreen`, ensuring clean autohiding of system chrome.
- **Native Inactive Grey Traffic Lights (Layer-Backed Opaque Overlays)**:
  - Configured `[window setBackgroundColor:[NSColor windowBackgroundColor]]` instead of `clearColor`.
  - Injected native 12x12pt `CALayer` overlays on each standard window button (`_NSThemeWidget` for close, miniaturize, and zoom) with macOS-spec solid disabled grey fill (`#CECECE` / `NSColor(white: 0.81, alpha: 1.0)`) and subtle border (`#ADADAD` / `NSColor(white: 0.68, alpha: 1.0)`).
  - Listens to `NSWindowDidResignKeyNotification`, `NSWindowDidBecomeKeyNotification`, `NSApplicationDidResignActiveNotification`, and `NSApplicationDidBecomeActiveNotification`.
  - When the window or application loses focus (inactive), the overlays are immediately unhidden (`isHidden = false`), reliably displaying crisp native macOS disabled grey circles even when DarkAqua mode draws 14% translucent white on light parchment backgrounds. When the window regains key focus (active), the overlays are immediately hidden (`isHidden = true`), revealing the standard Apple red, yellow, and green traffic lights with zero latency. Button hit testing and window actions remain 100% native.
- **Menu Bar Persistence Across Spaces & Minimizing**:
  - Registered `NSApplicationDidBecomeActiveNotification`, `NSWindowDidBecomeKeyNotification`, and `NSWindowDidDeminiaturizeNotification` to re-assert `[NSApp setMainMenu:GLOBAL_MAIN_MENU]` whenever the app or window regains focus across virtual desktops (Spaces) or after minimizing.
  - Explicitly configured `NSApplicationActivationPolicyRegular (0)` and preserved `NSWindowCollectionBehaviorParticipatesInCycle (32)` to ensure macOS WindowServer retains the app within Space switching cycles.
- **Native Titlebar Double-Click (Minimize / Zoom)**:
  - Swizzled `sendEvent:` on the window class to intercept double-click events in the top 52px Tall Titlebar header.
  - Dynamically reads the user's macOS system preference `AppleActionOnDoubleClick` from `NSUserDefaults` (*System Settings > Desktop & Dock > Double-click a window's title bar to...*).
  - Automatically invokes `performMiniaturize:` (if set to Minimize or default) or `performZoom:` (if set to Zoom/Maximize).

---

## 5. [2026-11-06] Tag Aggregation, Suggestions & Explorer Integration (v0.9.0)

This section documents the introduction of the Tag system: backend frequency aggregation, real-time auto-suggestions, and bottom bar flyout exploration.

### 5.1 UX & Information Architecture Philosophy
1. **Separation from Primary Hierarchies**:
   - In literature management, **Field (领域)** is top-level academic taxonomy and **Project (项目)** is contextual task tracking. These remain primary navigation trees in the left sidebar.
   - **Tags (标签)** are granular, flat, and numerous (often dozens or hundreds per vault). Embedding them directly as permanent sidebar trees would bloat the sidebar and disrupt visual hierarchy.
   - Therefore, Tag exploration is implemented via a lightweight button at the bottom of the left sidebar, which summons a non-intrusive Flyout / Popover panel on demand.
2. **Multi-Select Tag Filtering (AND Logic)**:
   - Papers frequently carry multiple tags (e.g. `optics` + `photodetector`). A single-select tag filter is overly restrictive for literature discovery.
   - Tag filtering supports **multi-selection**: selecting multiple tags filters papers matching *all* selected tags (intersection / AND logic).
   - The flyout shows a clear summary banner with chips for all active tags, with individual removal (`xmark`) as well as a one-click "Clear All" (`清除全部`) action.
3. **Preventing Tag Fragmentation & Typos (Auto-Suggest)**:
   - Without suggestions, users frequently create slightly mismatched tags (e.g. `laser`, `Lasers`, `laser-source`).
   - Typing in the inspector now displays real-time auto-complete candidates derived from the backend's known tag frequency list, prioritizing prefix matches and higher-frequency usage.
4. **UI Consistency & Asset Reuse**:
   - The tag display in the flyout reuses the existing `TagChip` / `MetroTagChip` styling from the right inspector, replacing the deletion cross with a literature count badge (`[count]`).
   - Tags and projects are arranged in priority **horizontal wrapping layouts** (`FlexboxLayout` with `flex-wrap: wrap`) to maximize space efficiency instead of wasting vertical space on one-tag-per-line layouts.
   - Individual chips feature automatic text ellipsis (`overflow: elide;`) to prevent overflowing right inspector bounds.
   - Added unified vector icon `ui/icons/tag.svg` (24x24 Lucide stroke style) for dual-platform reuse.

---

### 5.2 Shared Rust Core Changes (`src/state.rs`, `src/main.rs`, `ui/models.slint`)
1. **State Management (`src/state.rs`)**:
   - `pub filter_tags: Vec<String>`: Multi-select active tag filters.
   - `pub fn toggle_filter_tag(&mut self, tag: &str)`: Adds or removes a tag from the active filter set.
   - `pub fn clear_filter_tags(&mut self)`: Clears all active tag filters.
   - `pub fn is_tag_filtered(&self, tag: &str) -> bool`: Checks if a specific tag is currently active.
   - Integrated into `filtered_items()`: requires `item.tags` to contain all tags in `filter_tags` (AND intersection).
   - `pub tag_sort_mode: i32`: `0` for Frequency Descending (count descending, then alphabetical), `1` for Alphabetical (A-Z).
   - `pub fn tag_counts(&self) -> Vec<(String, usize)>`: Aggregates tags across all non-discarded papers and sorts according to `tag_sort_mode`.
   - `pub fn get_tag_suggestions(&self, prefix: &str, current_tags: &[String], limit: usize) -> Vec<String>`: Returns candidates matching the prefix (case-insensitive), excluding tags already present on the selected paper.
   - Unit tests: `test_tag_aggregation_suggestions_and_filter` verifying multi-selection, suggestions, and aggregation.
2. **UI Synchronization (`sync_ui` in `src/main.rs`)**:
   - Binds `tag_counts()` to Slint's `tag-categories` model using `SlintCategoryItem { name, count, is_selected }`.
   - Binds `ui.set_filter_tags_count(...)` and `ui.set_tag_sort_mode(...)`.
   - Clears `filter_tags` when resetting filters or switching vaults.
3. **Registered Callbacks (`src/main.rs`)**:
   - `on_select_tag`: Toggles tag in `filter_tags`.
   - `on_clear_filter_tags`: Clears all active tag filters.
   - `on_toggle_tag_flyout`: Toggles flyout visibility.
   - `on_set_tag_sort_mode`: Updates sort mode (`0` vs `1`) and pushes re-sorted tag list.
   - `on_filter_tag_suggestions`: Computes candidates matching typed prefix and sets `show_tag_suggestions`.
   - `on_apply_tag_suggestion`: Commits selected candidate directly into paper frontmatter and closes suggestions.

---

### 5.3 Slint Property & Callback Parity (All UI Definitions)
The following properties and callbacks are declared across `ui/appwindow_windows.slint`, `ui/appwindow_macos.slint`, and `ui/appwindow.slint`:
```slint
// In ui/models.slint
export struct SlintCategoryItem {
    name: string,
    count: int,
    is_selected: bool,
}

// In AppWindow definitions:
// Properties
in-out property <[SlintCategoryItem]> tag-categories: [];
in-out property <int> filter-tags-count: 0;
in-out property <bool> show-tag-flyout: false;
in-out property <int> tag-sort-mode: 0; // 0: By Count, 1: By Alphabetical
in-out property <[string]> tag-suggestions: [];
in-out property <bool> show-tag-suggestions: false;

// Callbacks
callback select-tag(string);
callback clear-filter-tags();
callback toggle-tag-flyout();
callback set-tag-sort-mode(int);
callback filter-tag-suggestions(string);
callback apply-tag-suggestion(string);
```

---

### 5.4 Windows Metro UI Implementation Details (`ui/appwindow_windows.slint`)
1. **Metro App Bar Button**:
   - Added circular `MetroAppBarButton` ("标签" / "Tags") to the bottom of Pane 1, styled alongside Vault Switcher, Sync, and Settings.
   - Button active state strictly binds to `is-active: root.show-tag-flyout`. When clicking outside to dismiss the flyout, the button immediately restores its default state.
   - Label color remains readable (`label-color: #2c2523`) in all states.
2. **Tag Flyout Popover & Light-Dismiss Overlay**:
   - Rendered as a root-level light-dismiss overlay above the App Bar (`y: parent.height - self.height - 56px`, `height: 330px`, `width: 250px`, `x: 10px`).
   - Sits strictly within the left sidebar bounds (Pane 1 preferred width 270px) with clean 10px margins on both sides, never protruding into the middle literature stream.
   - Covered by a full-window transparent backdrop TouchArea: clicking anywhere outside the flyout (Pane 1, middle literature stream, or right inspector) immediately closes the flyout, restoring the Tag button's default visual state.
   - Header displays total unique tag count and sort mode pills (`按频次` / `Freq` vs `按字母` / `A-Z`).
   - When one or more tags are active (`filter-tags-count > 0`), shows an active tag bar with removable chips and a `清除全部` button.
   - Tags container uses `Flickable` with bounded `width: parent.width;` (230px) and `FlexboxLayout { flex-wrap: wrap; spacing: 6px; }`. Tags flow horizontally and cleanly wrap to subsequent lines without being truncated at line ends.
   - `MetroTagChip` uses `chip-max-width: 215px`, unconstrained child layout without `alignment: center`, `horizontal-stretch: 1; overflow: elide` on `Text`, and `horizontal-stretch: 0` on badges. This guarantees that oversized tag names elide gracefully (`...`) before the count badge without exceeding the 250px container or getting cut off.
   - Active tags in the cloud highlight with solid accent background and contrasting text color.
3. **Inspector Layout & Dimensions**:
   - Pane 3 width set to `preferred-width: 340px` (`min-width: 320px`, `max-width: 400px`, `horizontal-stretch: 0`), restoring balanced proportions with the literature stream.
   - All internal buttons (`MetroButton`) feature `overflow: elide` and adaptive horizontal padding (`padding-h`), completely resolving button truncation in English mode (e.g. "AI-Skimmed", "Deep-Read", "Discarded", "Copy BibTeX", "Unrated").
   - Inspector is wrapped in a vertical `Flickable` to avoid overflow on smaller screen heights.
   - Section headers (PROJECTS, TAGS) and input rows have dedicated heights and spacing (`spacing: 6px; alignment: start;`), eliminating awkward gaps when 0 items exist.
   - Projects and tags use `FlexboxLayout { flex-wrap: wrap; }` with `overflow: elide` on `MetroTagChip`, guaranteeing that chips wrap within inspector boundaries and never escape the window.
   - Auto-suggest candidates are rendered directly **in-flow** within the Tags section (below the input row and above existing tags). This prevents candidates from ever being obscured by the subsequent "System Operations" block.
4. **Enhanced `MetroTagChip`**:
   - Added `has-count: bool`, `count: int`, `clickable: bool`, `removable: bool`, and `callback clicked()`.
   - Text label configured with `horizontal-stretch: 1; overflow: elide` while badge and close icons stay pinned with `horizontal-stretch: 0`.
5. **Middle Stream Reset Button Hover Styling**:
   - The middle column reset filter button's hover state binds to `hover-bg: root.theme.red` with `#ffffff` icon inversion, aligning with standard warning/destructive feedback semantics across themes rather than primary accent colors.

---

### 5.5 Guidelines for macOS Implementation
When wiring the macOS UI in `ui/appwindow_macos.slint` / `ui/appwindow.slint`:
1. **Left Sidebar Button**:
   - Place a Tag button in the bottom control bar alongside Vault and Reload buttons (`ui/icons/tag.svg`), preserving Apple HIG aesthetics.
2. **Popover Panel**:
   - Use a floating card with `root.theme.mantle` background, subtle border, and rounded corners (`border-radius: 8px`).
   - Display sort switch controls (segmented control or pill buttons) and bind to `root.set-tag-sort-mode(mode)`.
   - Render tag chips using `TagChip` with count badges in a wrapping `FlexboxLayout`, binding clicks to `root.select-tag(cat.name)`.
   - Support multi-selection by rendering active tags in highlighted state and including a clear button bound to `root.clear-filter-tags()`.
3. **Inspector Auto-Suggest & Tag Cloud**:
   - Position suggestions in-flow or in an overlay container under the tag `TextInput`.
   - Render suggestion chips and bind clicks to `root.apply-tag-suggestion(sugg)`.
   - Wrap projects and tags in `FlexboxLayout` with eliding text to ensure clean responsive behavior.

---

---

## 6. [2026-12-12] Physical Index-Card Stack View & macOS Native Haptics (v1.0.0 · branch `stack` · macOS 15.8.4)

This section documents the experimental quick-browse **Stack View** (physical index-card deck) developed on local branch `stack` (`v1.0.0`, verified on macOS 15.8.4 Build `24H326`), together with shared cross-platform Slint/Rust parity hooks.

### 6.1 Quick-Browse Bidirectional Stack View (`ui/stack_view.slint`, `ui/icons/stack.svg`)
1. **Purpose & Toolbar Toggle**:
   - Added a dedicated quick-browse mode toggle button in the middle main pane header (`"卡片"` in zh / `"Stack"` in en) using the new vector icon `ui/icons/stack.svg` (24×24 Lucide stroke style).
   - Designed specifically for rapid literature scanning without replacing the default `ListView`; clicking the active toggle button or pressing `Esc` returns immediately to the standard list while preserving selection.
2. **Symmetric Bidirectional Card-Drawer Physics**:
   - Implemented `StackView` and `PhysicalIndexCard` in `ui/stack_view.slint` using a continuous animated `deck-pos` float (`cubic-bezier(0.22, 1.0, 0.36, 1.0)`) anchored on `center-idx = Math.round(deck-pos)` and painted back-to-front (`[4, -4, 3, -3, 2, -2, 1, -1, 0]`).
   - **Upper stack (`+1..+4`)**: Upcoming cards fan upward behind the hero card with visible top index strips (`#idx`, star badge, filename/citekey, year, reading status); hovering lifts the tab `-7px`.
   - **Center hero card (`0`)**: Brightened cotton-paper cardstock (`theme.base` blended with a 56% warm white wash) floating over a recessed `theme.crust` / `theme.mantle` tray so the active card stands out crisply while harmonizing with all 5 themes.
   - **Lower stack (`-1..-4`)**: Already-flipped cards tuck smoothly beneath the hero card with deeper shading contrast and an exposed bottom index title strip so previously viewed items remain scannable and clickable (`+7px` hover nudge).
   - **Input Ergonomics**: Supports trackpad/mouse wheel scrolling (with direction-reversal reset), keyboard (`↑`/`↓`/`←`/`→`/`j`/`k`/`Space`/`Home`/`End`/`Esc`), vertical drag-to-flip on the front card, direct clicks on upper/lower peeking edges, and an interactive bottom deck scrubber rail.
3. **Shared Core & Localization Parity (`ui/models.slint`, `src/i18n.rs`, `src/main.rs`)**:
   - Added 6 localized keys to `I18nStrings` (`view_stack`, `stack_prev`, `stack_next`, `stack_hint`, `stack_empty_summary`, `unknown_authors`) across `ui/models.slint`, `src/i18n.rs`, and all three `ui/appwindow*.slint` files.
   - Declared `in-out property <bool> stack-view-active`, `in-out property <int> stack-index`, and `callback trigger-haptic(int)` across `ui/appwindow_macos.slint`, `ui/appwindow.slint`, and `ui/appwindow_windows.slint` for full cross-platform compilation parity.
   - Updated `sync_ui()` in `src/main.rs` to clamp and synchronize `stack_index` whenever filters, search queries, or vaults change.
4. **macOS-Exclusive Force Touch Haptic Feedback (`src/vibrancy.rs`)**:
   - Added `pub fn trigger_stack_haptic(kind: i32)` in `src/vibrancy.rs`, invoking AppKit's `NSHapticFeedbackManager.defaultPerformer` via direct `libobjc` FFI under `#[cfg(target_os = "macos")]` (zero-cost no-op on Windows/Linux).
   - **Hover (`kind == 0`)**: Whisper-light `NSHapticFeedbackPatternLevelChange (2)` with `50ms` cooldown and a `90ms` post-flip suppression window so deck motion underneath a stationary cursor never double-triggers.
   - **Card Flip (`kind == 1`)**: Crisp `NSHapticFeedbackPatternAlignment (1)` for deliberate single flips; automatically lightens to `LevelChange (2)` during rapid scrolling/scrubbing (`<105ms` cadence) and enforces a `40ms` minimum spacing (~25Hz cap) with `NSHapticFeedbackPerformanceTimeNow (1)` to prevent tactile smearing.

### 6.2 Optical Icon-Text Vertical Alignment Fix (`ui/appwindow_macos.slint`, `ui/appwindow.slint`, `ui/stack_view.slint`)
1. **Problem**: Across icon-plus-text controls (sidebar perspective tabs, toolbar buttons, star/numeric badges, search box, and Stack card headers), Chinese labels aligned cleanly with icons while English letters and digits appeared shifted ~1px upward.
2. **Root Cause (Verified via CoreText on macOS 15.8.4)**:
   - Slint's `default-font-family` expects a single font family name rather than a CSS comma-separated fallback list.
   - The previous string (`"-apple-system, BlinkMacSystemFont, 'SF Pro Text', 'PingFang SC', 'Segoe UI', sans-serif"`) failed to match any font family in CoreText and silently fell back to `Helvetica` for Latin/digits (`12px`: `ascent = 9.24`, `descent = 2.76`, visual center of capitals/digits shifted `-0.78px` to `-1.06px` above line-box center), whereas CJK characters fell back to `PingFang SC` (`delta ≈ ±0.03px`).
3. **Solution & Pure-English macOS Availability**:
   - Changed `default-font-family` in `ui/appwindow_macos.slint` (and synced `ui/appwindow.slint`) to `"PingFang SC"`, unifying Latin, digits, and Chinese under a single vertical metric system (`+0.00px` to `+0.12px` center accuracy across all scripts).
   - Verified via CoreText (`kCTFontURLAttribute`) on macOS 15.8.4 that `PingFang SC` resides in macOS's immutable Signed System Volume reserved framework (`/System/Library/PrivateFrameworks/FontServices.framework/Resources/Reserved/PingFangUI.ttc`), guaranteeing availability on **all macOS installations globally including pure-English locales** with zero Chinese language packs installed.
   - Adjusted multi-line title `max-height` in `ui/stack_view.slint` (`66px` → `70px`) to accommodate `PingFang SC`'s taller line box cleanly without clipping 3-line titles.
4. **Windows Parity Note**:
   - `ui/appwindow_windows.slint` retains its existing `default-font-family` string untouched in this branch; if similar Latin/CJK optical offset is observed on Windows DirectWrite, migrate it to a single family name (e.g., `"Microsoft YaHei UI"` or `"Segoe UI"`).

---

## 7. [2026-12-12] Indecks v1.1.0 Rebrand, New APCA-Calibrated Themes & Layout Fixes (branch `macOS`)

### 7.1 Brand Rename to `Indecks` & Version Bump (`v1.1.0`)
1. **Crate, Binary & Metadata**:
   - Renamed package in `Cargo.toml` from `lx-index` (`1.0.0`) to `indecks` (`1.1.0`); updated `src/main.rs` crate imports (`use indecks::...`), `build.rs` (`ProductName = "Indecks"`), `scripts/package_macos.sh` (`Indecks.app`, `com.lucentia.indecks`, `indecks-1.1.0-macOS.dmg`), and `scripts/package_windows.ps1` (`indecks.exe`, `indecks-1.1.0-windows-x64.zip`).
   - Updated all UI titles, sidebar brand headers, About modals, macOS native menu bar & fullscreen title (`src/vibrancy.rs`), folder picker prompts (`src/ops.rs`), bilingual localization (`src/i18n.rs`), and bilingual documentation (`README.md`, `README_zh.md`) to **Indecks** (`v1.1.0`).
2. **Lossless Config Migration (`src/state.rs`)**:
   - Updated primary config path to `<config_dir>/indecks/config.yaml` while retaining automatic read fallback to legacy `<config_dir>/lx-index/config.yaml` so existing users preserve vaults and preferences seamlessly on upgrade.

### 7.2 Two New APCA-Calibrated Color Schemes (`src/theme.rs`, `src/i18n.rs`, `ui/models.slint`, `ui/appwindow*.slint`)
1. **`Persimoon Dawn` (`id: "persimoon_dawn"`, Chinese: `柿月破晓 · Persimoon Dawn`) — New Default**:
   - Designed from `persimoon.md` / `persimoon.html` (`Persimoon Dawn` flavor) and calibrated against APCA (Lc) contrast targets while respecting all Persimoon guardrails (surface-only `minttint`, no light-mode `apricite`/`blushsky` text, and deep sea ink `#243447` strictly reserved for primary typography, never decorative elements).
   - Uses `Maple` (`#BE5D65`, APCA `Lc +61.3` on `#F5F2EB`, `Lc -74.4` white button text) as primary action accent, twilight pink-purple (`#855A92`, `Lc +69.2`) as secondary/tag accent, and twilight lavender (`#5B649E`, `Lc +70.2`), mint (`#337872`), celadon (`#467554`), and amber (`#9E6F28`) for semantic status roles.
   - `AppTheme::default()`, `AppTheme::by_id()` fallback, `AppState::new()`, and all Slint default `theme` / `current-theme-id` properties now default to `persimoon_dawn` (preserving explicit `"parchment"` backward compatibility).
2. **`Everforest` (`id: "everforest"`, Chinese: `幽林常青 · Everforest`)**:
   - Soft sage-cream paper (`#F3EFE0` / `#EAE5D2` / `#E0DAC5`) paired with deepened, low-glare forest slate ink (`#394642`, APCA `Lc +83.3`), deep evergreen pine (`#2F6B53`, `Lc +71.4`, white button text `Lc -86.2`), and deep moss (`#4F6D24`, `Lc +69.9`).
3. **Scrollable Theme Picker**:
   - Wrapped the Settings → Color Palette list (now 7 themes) in a `Flickable` across `ui/appwindow.slint`, `ui/appwindow_macos.slint`, and `ui/appwindow_windows.slint` to prevent vertical overflow.

### 7.3 Visual Layout Bug Fixes (`ui/appwindow.slint`, `ui/appwindow_macos.slint`, `ui/appwindow_windows.slint`)
1. **Center Pane Status Bar Misplacement**:
   - Fixed a nesting bug where the bottom document-count status bar (`root.status-bar-text`) and its top divider were accidentally placed inside `if root.star-filter-open : Rectangle`, causing the bar to be hidden normally and appear floating in the vertical center of Pane 2 when opening the star filter popover. Moved both elements into Pane 2's main `VerticalLayout` bottom.
2. **Inspector Tags Cloud Overlap & Section Spacing**:
   - Wrapped `inspector-tags` and `inspector-projects` `FlexboxLayout` blocks inside explicit `Rectangle { height: <cloud>.preferred-height; ... width: parent.width; }` containers so Slint accurately accounts for wrapped multi-row heights, and removed the redundant divider under Tags Manager in `ui/appwindow.slint` / `ui/appwindow_macos.slint` that previously cut through the final tag row and compressed spacing before System Actions.

---

*Document version: 1.1.0 — Updated 2026-12-12 on macOS for Indecks v1.1.0 rebrand, Persimoon Dawn & Everforest themes, and UI layout fixes.*
