---
title: Tool reference
nav_order: 2
---

# Tool reference

[README](../README.md) · [Tool reference](tools.md) · [Headless mode](headless.md) · [Agent tooling](agent-tooling.md) · [Schemas](schemas.md) · [Changelog](../CHANGELOG.md)

The reference uses `tabIdentifier` for tools that target an Xcode window. In [headless mode](headless.md#headless-mode), those tools use `workspaceIdentifier` instead. Workspace management tools below document their own parameters. See the [schemas](schemas.md#schema) for the tool definitions captured in each mode.

> **Xcode 27.3:** `tabIdentifier`/`workspaceIdentifier` is required on every tool that takes it. The tables below mark it optional, as in Xcode 27. See [Xcode 27.3](../CHANGELOG.md#xcode-273).

## Tools at a glance

Each tool links to its full entry in the [tool reference](#tool-reference).

Grouped the way Apple groups them in its *Xcode MCP Tools for Agents* overview (Xcode 27.0).

**[Workspaces and Projects](#workspaces-and-projects)** — find your way around, open workspaces, create projects and targets

| Tool | What it does |
|---|---|
| [XcodeListWindows](#xcodelistwindows) | List open Xcode windows and their `tabIdentifier`s |
| [XcodeGetCurrentFile](#xcodegetcurrentfile) | Get the file the user is looking at, with the selection |
| [XcodeListWorkspaces](#xcodelistworkspaces) | List workspaces open in the headless server |
| [XcodeOpenWorkspace](#xcodeopenworkspace) | Open a workspace and get its identifier |
| [XcodeCloseWorkspace](#xcodecloseworkspace) | Close a workspace |
| [XcodeListTemplates](#xcodelisttemplates) | List project/target templates and their options |
| [XcodeNewProject](#xcodenewproject) | Create a project from a template |
| [XcodeNewTarget](#xcodenewtarget) | Add a target from a template |
| [XcodeMessageSend](#xcodemessagesend) | Send a named message to Xcode *(27.3)* |

**[Files](#files)** — the familiar file tools, but through the project navigator

| Tool | What it does |
|---|---|
| [XcodeLS](#xcodels) | List files and groups at a project path |
| [XcodeGlob](#xcodeglob) | Find files by wildcard pattern |
| [XcodeGrep](#xcodegrep) | Search file contents by regex |
| [XcodeRead](#xcoderead) | Read a file with line numbers |
| [XcodeWrite](#xcodewrite) | Create or overwrite a file — new files are added to the project |
| [XcodeUpdate](#xcodeupdate) | Edit a file by find-and-replace |
| [XcodeMakeDir](#xcodemakedir) | Create a directory/group |
| [XcodeMV](#xcodemv) | Move, copy, or rename |
| [XcodeRM](#xcoderm) | Remove from the project, optionally from disk |

**[Configuration](#configuration)** — targets, schemes, run destinations, and settings without touching `project.pbxproj`

| Tool | What it does |
|---|---|
| [XcodeListTargets](#xcodelisttargets) | List targets with product type and role flags |
| [XcodeListSchemes](#xcodelistschemes) | List schemes and identify the active one |
| [XcodeSwitchScheme](#xcodeswitchscheme) | Change the active scheme |
| [XcodeListRunDestinations](#xcodelistrundestinations) | List run destinations for the active scheme |
| [XcodeSwitchRunDestination](#xcodeswitchrundestination) | Change the active run destination |
| [GetTargetBuildSettings](#gettargetbuildsettings) | Read all build settings of a target |
| [UpdateTargetBuildSetting](#updatetargetbuildsetting) | Set, append to, or delete a build setting |
| [GetFileCompilerFlags](#getfilecompilerflags) | Read per-file compiler flags |
| [UpdateFileCompilerFlags](#updatefilecompilerflags) | Set, append to, or delete per-file compiler flags |
| [AddEntitlement](#addentitlement) | Add an entitlement for a restricted capability |
| [AddInfoPlist](#addinfoplist) | Add or update an Info.plist key |

**[Build and Run](#build-and-run)** — compile, check for issues, launch, inspect

| Tool | What it does |
|---|---|
| [BuildProject](#buildproject) | Build the active scheme and wait for the result |
| [GetBuildLog](#getbuildlog) | Read errors and warnings from the last build |
| [XcodeRefreshCodeIssuesInFile](#xcoderefreshcodeissuesinfile) | Get current diagnostics for one file |
| [XcodeListNavigatorIssues](#xcodelistnavigatorissues) | Read the Issue Navigator |
| [RunProject](#runproject) | Run the active scheme (Cmd+R) |
| [GetConsoleOutput](#getconsoleoutput) | Read stdout, stderr, and OSLog from a launch session |
| [StopProject](#stopproject) | Stop the running app (Cmd+.) |

**[Previews and Debugging](#previews-and-debugging)** — see and poke at code without a full run

| Tool | What it does |
|---|---|
| [RenderPreview](#renderpreview) | Build and snapshot a SwiftUI preview |
| [RunCodeSnippet](#runcodesnippet) | Build and run a snippet in the context of a source file |
| [InvokeDebuggerCommand](#invokedebuggercommand) | Send an lldb command to the active debug session |

**[Testing](#testing)** — everything runs against the active scheme's active test plan

| Tool | What it does |
|---|---|
| [XcodeListTestPlans](#xcodelisttestplans) | List test plans and identify the active one |
| [XcodeSwitchTestPlan](#xcodeswitchtestplan) | Change the active test plan |
| [GetTestList](#gettestlist) | Discover test identifiers |
| [RunAllTests](#runalltests) | Run the whole test plan |
| [RunSomeTests](#runsometests) | Run specific tests by identifier |
| [GetCodeCoverage](#getcodecoverage) | Read coverage from the last test run *(27.3)* |

**[Devices and Simulators](#devices-and-simulators)** — drive a simulator or device and see what happened

| Tool | What it does |
|---|---|
| [DeviceInteractionStartSession](#deviceinteractionstartsession) | Start a session without a workspace |
| [DeviceInteractionStartWorkspaceSession](#deviceinteractionstartworkspacesession) | Start a session bound to a workspace |
| [DeviceInteractionInstallAndRun](#deviceinteractioninstallandrun) | Build, install, and launch the app on the device |
| [DeviceInteractionSynthesize](#deviceinteractionsynthesize) | Tap, swipe, type, press buttons — and capture the result |
| [DeviceInteractionEndSession](#deviceinteractionendsession) | End the session |

**[Localization](#localization)** — String Catalogs

| Tool | What it does |
|---|---|
| [LocalizationPlanner](#localizationplanner) | Prepare the project for a locale — call first |
| [StringCatalogRead](#stringcatalogread) | List keys by translation state for a locale |
| [StringCatalogTranslationContext](#stringcatalogtranslationcontext) | Get the source text and context for a key — `StringCatalogContext` before 27.3 |
| [StringCatalogWriteTranslation](#stringcatalogwritetranslation) | Write a translation — `StringCatalogEdit` before 27.3 |
| [LocalizationStatus](#localizationstatus) | Count remaining localization work *(27.3)* |
| [StringCatalogReadMetadata](#stringcatalogreadmetadata) | Get state, symbol, and issues for keys *(27.3)* |
| [StringCatalogWriteStrings](#stringcatalogwritestrings) | Add, change, or remove strings *(27.3)* |

**[Crashes and Performance](#crashes-and-performance)** — field data from real users

| Tool | What it does |
|---|---|
| [GetTopCrashIssues](#gettopcrashissues) | Top crash signatures of the last 14 days |
| [GetCrashIssueLogs](#getcrashissuelogs) | Logs and triage guidance for one crash |
| [GetTopFieldPerformanceIssues](#gettopfieldperformanceissues) | Launch, hang, disk, and memory regressions |
| [GetFieldPerformanceIssueLogs](#getfieldperformanceissuelogs) | Logs and traces for one performance issue |

**[Documentation](#documentation)** — Apple Developer Documentation

| Tool | What it does |
|---|---|
| [DocumentationSearch](#documentationsearch) ⚠️ | Semantic search over Apple Developer Documentation |

## Workspaces and Projects

### XcodeListWindows

Lists current Xcode windows and their workspace information. Use this to obtain `tabIdentifier` values needed by all other tools.

**Parameters:** None

**Example:**
```
XcodeListWindows()
```

### XcodeGetCurrentFile

Gets information about the currently active file in the Xcode editor, including file path, content, and selection. Returns content in `cat -n` format.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `includeContent` | boolean | No | Include file content in the response |
| `includeSelection` | boolean | No | Include current selection information |
| `offset` | integer | No | Line number to start reading from |
| `limit` | integer | No | Number of lines to read (default: up to 600) |

**Example:**
```
XcodeGetCurrentFile(tabIdentifier: "...", includeSelection: true)
```

### XcodeListWorkspaces

Lists the workspaces currently open in the headless server, with the identifier and path of each. Use a returned `workspaceIdentifier` (or an absolute path) to target other tools at a specific workspace.

**Parameters:** None

**Example:**
```
XcodeListWorkspaces()
```

### XcodeOpenWorkspace

Opens a workspace or project at the given path and returns its `workspaceIdentifier`, along with `workspacePath`, `activeScheme`, and `activeRunDestination`. Opening a project also grants its enclosing folder a permission entry — see [Permissions](headless.md#permissions).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `path` | string | Yes | Absolute path to the `.xcworkspace` or `.xcodeproj` to open |

**Example:**
```
XcodeOpenWorkspace(path: "/Users/username/Developer/MyApp/MyApp.xcodeproj")
```

### XcodeCloseWorkspace

Closes a workspace previously opened with `XcodeOpenWorkspace`.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `workspaceIdentifier` | string | Yes | Identifier returned by `XcodeOpenWorkspace` or `XcodeListWorkspaces` |

**Example:**
```
XcodeCloseWorkspace(workspaceIdentifier: "workspace-LKfjPJCMBL")
```

### XcodeListTemplates

Lists the target templates available in this Xcode install, with the option schema for each — the source of `templateIdentifier` and option keys for `XcodeNewTarget`. The unfiltered listing is large (~200 templates) and returns empty `options` for each entry; always pass at least one filter to get full options. Inline results are capped at 100; the complete list is written to `fullTemplateListPath`.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `kind` | string | No | Template kind: `target` (default), or `project` in [headless mode](headless.md#headless-mode) to feed `XcodeNewProject` |
| `platformFilter` | string[] | No | Platform identifiers or names (e.g. `ios`, `macos`). Multi-platform and platform-generic templates are always included |
| `categoryFilter` | string[] | No | Substrings matched against the category (e.g. `Application`, `Framework & Library`) |
| `nameFilter` | string | No | Substring matched against the template name (e.g. `Widget`) |
| `templateIdentifier` | string | No | Exact identifier — returns just that template with its options |

**Example:**
```
XcodeListTemplates(platformFilter: ["ios"], categoryFilter: ["Framework & Library"])
```

### XcodeNewProject

Creates a new Xcode project from a template and writes it to disk in a subdirectory of `destinationPath` named after `productName`. Discover `templateIdentifier` values and their options with `XcodeListTemplates(kind: "project")`. Open the result with `XcodeOpenWorkspace`.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `templateIdentifier` | string | Yes | Template to instantiate (e.g. `com.apple.dt.unit.storyboardApplication`) |
| `productName` | string | Yes | Product name — becomes the project filename and default target name |
| `destinationPath` | string | Yes | Directory the project is created in |
| `options` | object | No | Template-specific options from `XcodeListTemplates`. All values are strings; checkboxes take `true`/`false`, `YES`/`NO`, or `1`/`0`; popups must use a value from `possibleValues`. Do **not** pass `productName` or `organizationIdentifier` here |
| `organizationIdentifier` | string | No | Bundle identifier prefix (e.g. `com.example`) |
| `teamIdentifier` | string | No | Development team ID for code signing |

**Example:**
```
XcodeNewProject(templateIdentifier: "com.apple.dt.unit.multiplatformApp", productName: "MyApp", destinationPath: "/Users/username/Developer", options: ["languageChoice": "SwiftUI"])
```

### XcodeNewTarget

Adds a target to a project from a template. Discover `templateIdentifier` values and their options with `XcodeListTemplates`. Some templates derive a different target name from `productName` (e.g. Widget Extension appends `Extension`) — use the returned `targetName` for follow-up calls. If "Autocreate schemes" is on, a scheme may be created and activated; the result reports `activeSchemeName`.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `templateIdentifier` | string | Yes | Template to instantiate (e.g. `com.apple.dt.unit.iosFramework`) |
| `productName` | string | Yes | Product name for the new target; must be unique within the destination project |
| `options` | object | No | Template options keyed by option identifier, values as strings. `productName`, `organizationIdentifier`, and `bundleIdentifierPrefix` are rejected here |
| `organizationIdentifier` | string | No | Bundle identifier prefix; defaults to the workspace's, or to the host app's when `embedInAppNamed` is set |
| `embedInAppNamed` | string | No | Existing app target to embed into (extensions, widgets, intents). Must live in the same project |
| `projectPath` | string | No | Owning `.xcodeproj`; required only in multi-project workspaces when `embedInAppNamed` doesn't disambiguate |

**Example:**
```
XcodeNewTarget(
  tabIdentifier: "...",
  templateIdentifier: "com.apple.dt.unit.iosFramework",
  productName: "MyFeature",
  options: { "languageChoice": "Swift" }
)
```

### XcodeMessageSend

> New in Xcode 27.3.

Sends a named message to Xcode and returns a JSON `response`, or an `error` description. Use `messages.list` to discover available messages; 27.3 returns `messages.list`, `messages.schema`, and `ping`. In headless mode the call currently fails with `Missing required key 'tabIdentifier'`.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | Yes | Workspace tab identifier |
| `message` | string | Yes | Dot-path message name (e.g. `ping`, `messages.list`) |
| `params` | object | No | Parameters for the message |

**Example:**
```
XcodeMessageSend(tabIdentifier: "...", message: "messages.list")
```

---

## Files

> **Xcode 27.3:** only `XcodeRM` is available in headless mode; the other tools in this section are listed by the windowed server only.

### XcodeLS

Lists files and directories in the Xcode project structure at a given path. Operates on the project navigator hierarchy, not the filesystem.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `path` | string | Yes | Project path to browse (e.g., `ProjectName/Sources/`) |
| `recursive` | boolean | No | List all files recursively (truncated at 100 lines). Default: `true` |
| `ignore` | string[] | No | Patterns to skip |

**Example:**
```
XcodeLS(tabIdentifier: "...", path: "MyApp/Sources/")
```

### XcodeGlob

Finds files in the Xcode project matching wildcard patterns. Supports `*`, `**`, `?`, `[abc]`, and `{swift,m}` syntax.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `pattern` | string | No | Glob pattern (e.g., `**/*.swift`). Defaults to `**/*` |
| `path` | string | No | Directory to search in (defaults to project root) |

**Example:**
```
XcodeGlob(tabIdentifier: "...", pattern: "**/*.swift")
```

### XcodeGrep

Searches file contents using regex patterns within the Xcode project structure.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `pattern` | string | Yes | Regex pattern to search for |
| `path` | string | No | File or directory to search in (defaults to root) |
| `glob` | string | No | Only search files matching this glob |
| `type` | string | No | File type shortcut (`swift`, `js`, `py`, etc.) |
| `outputMode` | string | No | `content`, `filesWithMatches` (default), or `count` |
| `ignoreCase` | boolean | No | Case-insensitive matching |
| `multiline` | boolean | No | Allow patterns to span multiple lines |
| `showLineNumbers` | boolean | No | Show line numbers (content mode only) |
| `linesBefore` | integer | No | Context lines before each match |
| `linesAfter` | integer | No | Context lines after each match |
| `linesContext` | integer | No | Context lines before and after each match |
| `headLimit` | integer | No | Stop after N results |

**Example:**
```
XcodeGrep(
  tabIdentifier: "...",
  pattern: "func viewDidLoad",
  type: "swift",
  outputMode: "content",
  linesAfter: 5
)
```

### XcodeRead

Reads file contents with line numbers (`cat -n` format). Supports offset/limit for large files.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `filePath` | string | Yes | Project-relative file path (e.g., `ProjectName/Sources/MyFile.swift`) |
| `offset` | integer | No | Line number to start reading from |
| `limit` | integer | No | Number of lines to read (default: up to 600) |

**Example:**
```
XcodeRead(tabIdentifier: "...", filePath: "MyApp/Sources/ContentView.swift")
```

### XcodeWrite

Creates or overwrites files in the Xcode project. Automatically adds new files to the project structure.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `filePath` | string | Yes | Project-relative file path |
| `content` | string | Yes | File content to write |

**Example:**
```
XcodeWrite(
  tabIdentifier: "...",
  filePath: "MyApp/Sources/NewFeature.swift",
  content: "import Foundation\n\nstruct NewFeature {\n}\n"
)
```

### XcodeUpdate

Edits files by finding and replacing text. Operates on project structure paths.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `filePath` | string | Yes | Project-relative file path |
| `oldString` | string | Yes | Text to find |
| `newString` | string | Yes | Replacement text (must differ from `oldString`) |
| `replaceAll` | boolean | No | Replace all occurrences. Default: `false` |

**Example:**
```
XcodeUpdate(
  tabIdentifier: "...",
  filePath: "MyApp/Sources/ContentView.swift",
  oldString: "Hello, World!",
  newString: "Hello, SwiftUI!"
)
```

### XcodeMakeDir

Creates directories and groups in the Xcode project navigator.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `directoryPath` | string | Yes | Project-relative path for the new directory |
| `directoryKind` | string | No | *Xcode 27.2.* `folder` (default) creates a file system synchronized (buildable) folder; `group` creates a classic group backed by a directory. Falls back to what the parent supports |

**Example:**
```
XcodeMakeDir(tabIdentifier: "...", directoryPath: "MyApp/Sources/ViewModels")
```

### XcodeMV

Moves, copies, or renames files and directories in the project navigator.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `sourcePath` | string | Yes | Source path in project navigator |
| `destinationPath` | string | Yes | Destination path or new name |
| `operation` | string | No | `move` or `copy` |
| `overwriteExisting` | boolean | No | Overwrite files at destination |

**Example:**
```
XcodeMV(
  tabIdentifier: "...",
  sourcePath: "MyApp/Sources/OldName.swift",
  destinationPath: "MyApp/Sources/NewName.swift"
)
```

### XcodeRM

Removes files and directories from the Xcode project. Optionally deletes underlying filesystem files.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `path` | string | Yes | Project path to remove |
| `recursive` | boolean | No | Remove directories and contents recursively |
| `deleteFiles` | boolean | No | Also move files to Trash. Default: `true` |

**Example:**
```
XcodeRM(tabIdentifier: "...", path: "MyApp/Sources/Deprecated.swift")
```

---

## Configuration

### XcodeListTargets

Lists targets in the workspace, optionally scoped to one project. Each entry carries the target name, containing project, product type, and role flags (`isTestTarget`, `supportsHostingTests`, `isAppExtension`, `isAggregate`). Hidden synthetic blueprints and Swift package products are excluded. Inline results are capped at 100; the full list is written to `fullTargetListPath` in grep-friendly format (`TARGET_NAME`, `CONTAINING_PROJECT`, `PRODUCT_TYPE_IDENTIFIER`, ...). Pass the returned `containingProjectPath` back as `projectPath` to other target-aware tools.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `projectPath` | string | No | Restrict the listing to one `.xcodeproj` (with or without the suffix) |
| `productTypeFilter` | string[] | No | Product-type identifiers, full or suffixed (e.g. `application`, `bundle.unit-test`). Any non-empty filter excludes aggregate targets |

**Example:**
```
XcodeListTargets(tabIdentifier: "...", productTypeFilter: ["application"])
```

### XcodeListSchemes

Lists all schemes in the workspace and identifies the active one, including sharing status and container project. Inline results are capped at 100 (active scheme first); the full list is written to `fullSchemeListPath`.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |

**Example:**
```
XcodeListSchemes(tabIdentifier: "...")
```

### XcodeSwitchScheme

Changes the active scheme. Use `XcodeListSchemes` to discover scheme names — pass the disambiguated name when multiple schemes share a name. May also adjust the active run destination automatically.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `schemeName` | string | Yes | Name (or disambiguated name) of the scheme to activate |

**Example:**
```
XcodeSwitchScheme(tabIdentifier: "...", schemeName: "MyApp")
```

### XcodeListRunDestinations

Lists run destinations for the active scheme, grouped like the Xcode picker (Devices, Simulators, Build, Incompatible, etc.) and identifies the active one. Inline results are capped at 40 (active destination first, "Incompatible" omitted by default); the full list is written to `fullRunDestinationListPath`.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `includeIncompatible` | boolean | No | Include "Incompatible" destinations inline. Default: `false` |

**Example:**
```
XcodeListRunDestinations(tabIdentifier: "...")
```

### XcodeSwitchRunDestination

Changes the active run destination for the active scheme (the scheme itself is left unchanged). Pass the destination's `displayTitle`, sourced from `XcodeListRunDestinations`, `XcodeSwitchScheme`, or this tool's own output.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `displayTitle` | string | Yes | Destination's disambiguated display title, as shown in the Xcode picker |

**Example:**
```
XcodeSwitchRunDestination(tabIdentifier: "...", displayTitle: "iPhone 17 Pro")
```

### GetTargetBuildSettings

Gets all build settings for an Xcode target. Use this rather than reading `project.pbxproj` directly.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `targetName` | string | Yes | Target name |
| `projectPath` | string | No | Path to the owning `.xcodeproj`; only needed when the target name is ambiguous |
| `buildSettingNames` | string[] | No | *Xcode 27.3.* Build setting names to return (e.g. `PRODUCT_NAME`, `SWIFT_*`). Case-insensitive, surrounding whitespace ignored, `*` matches any sequence of characters. Omitted → all settings; empty list → none |

*Xcode 27.3:* the output adds a required `notFound` — requested names or patterns that matched nothing; empty when `buildSettingNames` is omitted.

**Example:**
```
GetTargetBuildSettings(tabIdentifier: "...", targetName: "MyApp")
```

### UpdateTargetBuildSetting

Updates, appends to, or deletes a build setting on a target. Omit `buildSettingValue` to delete the setting. Use this rather than modifying `project.pbxproj` directly.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `targetName` | string | Yes | Target name |
| `buildSettingName` | string | Yes | Build setting name |
| `buildSettingValue` | string | No | New value (omit to delete the setting; don't convert `"NO"` to `"false"`) |
| `appendValue` | boolean | No | Append to the existing value instead of replacing it |
| `projectPath` | string | No | Path to the owning `.xcodeproj`; only needed when the target name is ambiguous |

**Example:**
```
UpdateTargetBuildSetting(
  tabIdentifier: "...",
  targetName: "MyApp",
  buildSettingName: "SWIFT_VERSION",
  buildSettingValue: "6.0"
)
```

### GetFileCompilerFlags

Gets the per-file compiler flags for a source file in a target — the value shown in the Compiler Flags column of Target > Build Phases > Compile Sources. Returns an empty string when none are set. Note: flags on `.swift` files often don't affect builds, since Swift compiles per-module — prefer `OTHER_SWIFT_FLAGS` at the target level.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `targetName` | string | Yes | Target whose build phase contains the file |
| `filePath` | string | Yes | Project-relative path to the source file |
| `projectPath` | string | No | Path to the owning `.xcodeproj`; only needed when the target name is ambiguous |

**Example:**
```
GetFileCompilerFlags(tabIdentifier: "...", targetName: "MyApp", filePath: "MyApp/Sources/Legacy.m")
```

### UpdateFileCompilerFlags

Updates, appends to, or deletes the per-file compiler flags for a source file. Use sparingly — prefer `UpdateTargetBuildSetting` unless a flag truly must apply to a single file (e.g. incrementally adopting `-fbounds-safety`). Note: flags on `.swift` files typically don't affect builds — prefer `OTHER_SWIFT_FLAGS` at the target level.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `targetName` | string | Yes | Target whose build phase contains the file |
| `filePath` | string | Yes | Project-relative path to the source file |
| `compilerFlags` | string | No | Space-separated flags (e.g. `"-DFOO=1 -Wno-unused-variable"`); omit to delete all |
| `appendValue` | boolean | No | Append to existing flags (space-separated) instead of replacing |
| `projectPath` | string | No | Path to the owning `.xcodeproj`; only needed when the target name is ambiguous |

**Example:**
```
UpdateFileCompilerFlags(
  tabIdentifier: "...",
  targetName: "MyApp",
  filePath: "MyApp/Sources/Legacy.m",
  compilerFlags: "-fno-objc-arc"
)
```

### AddEntitlement

Adds an entitlement to the project's entitlements file. Reserve this for restricted system capabilities — App Groups, Push Notifications, iCloud, paid transactions, privileged IPC, etc. Not for standard frameworks (SwiftUI, MapKit, CoreLocation...) or Info.plist privacy strings — use `AddInfoPlist` for those.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `targetName` | string | Yes | Target to add the entitlement to |
| `entitlementKey` | string | Yes | Entitlement key |
| `entitlementValueType` | string | Yes | `bool`, `string`, `int`, `stringArray`, or `dictionary` |
| `entitlementValue` | string | No | Value for `bool`/`string`/`int` types (`"true"`/`"false"` for bool) |
| `entitlementValueItems` | string[] | No | Values for `stringArray` type |
| `entitlementDictionaryItems` | string | No | JSON-encoded dictionary for `dictionary` type |
| `projectPath` | string | No | Path to the owning `.xcodeproj`; only needed when the target name is ambiguous |

**Example:**
```
AddEntitlement(
  tabIdentifier: "...",
  targetName: "MyApp",
  entitlementKey: "com.apple.security.application-groups",
  entitlementValueType: "stringArray",
  entitlementValueItems: ["group.com.example.myapp"]
)
```

### AddInfoPlist

Adds or updates an Info.plist key — privacy usage descriptions, App Transport Security, supported orientations, URL schemes, background modes, bundle metadata, etc. Not for entitlements — use `AddEntitlement` for restricted system capabilities.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `targetName` | string | Yes | Target to add the key to |
| `infoPlistKey` | string | Yes | Info.plist key (e.g., `NSCameraUsageDescription`) |
| `infoPlistValueType` | string | Yes | `bool`, `string`, `int`, `stringArray`, or `dictionaryArray`; *Xcode 27.2:* also `dictionary` |
| `infoPlistValue` | string | No | Value for `bool`/`string`/`int` types (`"true"`/`"false"` for bool) |
| `infoPlistValueItems` | string[] | No | Values for `stringArray` type |
| `infoPlistDictionaryItems` | string | No | JSON-encoded array of dictionaries for `dictionaryArray` type, or a JSON-encoded dictionary for `dictionary` (*Xcode 27.2*) |
| `projectPath` | string | No | Path to the owning `.xcodeproj`; only needed when the target name is ambiguous |

**Example:**
```
AddInfoPlist(
  tabIdentifier: "...",
  targetName: "MyApp",
  infoPlistKey: "NSCameraUsageDescription",
  infoPlistValueType: "string",
  infoPlistValue: "Used to scan documents"
)
```

---

## Build and Run

### BuildProject

Builds the Xcode project using the active scheme and waits for completion. The result carries the build outcome, any errors, and `fullLogPath` — the complete build log with command lines and task output.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `buildForTesting` | boolean | No | Also build test targets that a regular build would skip |

**Example:**
```
BuildProject(buildForTesting: true)
```

### GetBuildLog

Retrieves build log entries from the current or most recent build. Filter by severity, file pattern, or message regex.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `severity` | string | No | Minimum severity: `error` (default), `warning`, or `remark` |
| `pattern` | string | No | Regex to filter by message, task description, command line, or console output |
| `glob` | string | No | Glob to filter by file path or task location |

**Example:**
```
GetBuildLog(tabIdentifier: "...", severity: "warning")
```

### XcodeRefreshCodeIssuesInFile

Retrieves current compiler diagnostics (errors, warnings, notes) for a specific file.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `filePath` | string | Yes | Project-relative file path |

**Example:**
```
XcodeRefreshCodeIssuesInFile(
  tabIdentifier: "...",
  filePath: "MyApp/Sources/ContentView.swift"
)
```

### XcodeListNavigatorIssues

Lists issues from Xcode's Issue Navigator, including build errors, package resolution problems, and workspace configuration issues.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `severity` | string | No | Minimum severity: `error` (default), `warning`, or `remark` |
| `pattern` | string | No | Regex to filter by message |
| `glob` | string | No | Glob to filter by file path |

**Example:**
```
XcodeListNavigatorIssues(tabIdentifier: "...", severity: "warning")
```

### RunProject

Builds and runs the active scheme — equivalent to pressing Run (Cmd+R). Returns once the app has launched and is running.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `attachDebugger` | boolean | No | Attach the debugger to the launched process. Default: `false` |

> Use `InvokeDebuggerCommand` to debug (with `attachDebugger: true`), `GetConsoleOutput` to read logs, and `StopProject` to stop the app when finished.

**Example:**
```
RunProject(tabIdentifier: "...", attachDebugger: true)
```

### GetConsoleOutput

Retrieves stdout, stderr, and OSLog output from a running or completed app launch session, with regex, severity, and context-line filtering.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `launchSessionReference` | string | No | Launch session to read from. Defaults to the current/most recent session |
| `outputType` | string | No | `stdio`, `oslog`, or `all` (default) |
| `oslogSeverity` | string[] | No | Filter OSLog by severity: `error`, `fault`, `info`, `debug`, `default` |
| `pattern` | string | No | Regex to filter stdout/stderr text and OSLog messages |
| `contextLines` | integer | No | Context lines around pattern matches (like `grep -C`). Default: `0` |
| `includeMetadata` | boolean | No | Include OSLog metadata (subsystem, category, pid, tid, sender). Default: `false` |
| `tailLimit` | integer | No | Max lines to return from the end of the output. Default: `500` |

**Example:**
```
GetConsoleOutput(tabIdentifier: "...", outputType: "oslog", oslogSeverity: ["error", "fault"])
```

### StopProject

Stops the currently running app — equivalent to pressing Stop (Cmd+.). Reports that there's nothing to stop if no app is running.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |

**Example:**
```
StopProject(tabIdentifier: "...")
```

---

## Previews and Debugging

### RenderPreview

Builds and renders a SwiftUI preview, returning a snapshot of the resulting UI. The result identifies which preview was rendered via `displayName` and `sourceLineNumber`, matching the title and "Line N" subtitle in Xcode's canvas, and reports the actual `renderedDestination` (platform, device model, OS version), which may differ from the workspace's selected run destination. In the snapshot at `previewSnapshotPath`, areas of the framebuffer that fall outside the render destination's device screen are transparent.

> **Xcode 27.2:** the output is reorganized. The discovery fields move into one `supportedOverrides` object: `localizations`, `previewVariants`, `canvasControls`, `renderDestinations`, and the new `displayModes`. The snapshot path moves from `previewSnapshotPath` to `snapshot.path`. The render destination can be picked: pass an `identifier` from `supportedOverrides.renderDestinations` in `preferredRenderDestination`; `renderedDestination` gains a required `identifier`. `displayMode: "interactive"` renders the preview live and snapshots it after `snapshotDelay` seconds. `canvasControls.groupItems` entries are `{index, title?}` objects, and `errors` is always present. See [Xcode 27.2](../CHANGELOG.md#xcode-272).

> **Xcode 27.3:** the output adds `producibleOutputsByMode` — for each display mode the preview supports, a `displayMode` name and the `outputs` it produces. Fields not listed are omitted from the output for that mode. Per the release notes, snapshot filenames and metadata include the applied overrides, and interactive delayed snapshots work for macOS previews. `supportedOverrides` adds `previewVariantGroups`, describing multi-select groups and child groups scoped to a parent variant. See [Xcode 27.3](../CHANGELOG.md#xcode-273).

The override parameters are discovery-driven: call the tool once, read `supportedLocalizations`, `supportedPreviewVariantOverrides`, and `supportedCanvasControlOverrides` from the result, then pass values from those back in.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `sourceFilePath` | string | Yes | Project-relative path to the file containing the preview |
| `previewDefinitionIndexInFile` | integer | No | Zero-based index of the `#Preview` macro or `PreviewProvider` in the file. Default: `0` |
| `previewCanvasControlOverrides` | object | No | Canvas controls to override: `timelineIndex` (timeline position for Widgets/Live Activities), `toggleState` (boolean toggle control), `groupItemIndex` (which item of a `#Preview(arguments:)` set). Only meaningful for the controls listed in `supportedCanvasControlOverrides` |
| `previewLocalizationOverride` | string | No | Locale identifier to preview in (e.g. `"fr"`, `"ja"`), from `supportedLocalizations`. Don't call the tool in parallel when this is set |
| `preferredRenderDestination` | object | No | *Xcode 27.2.* Destination to render on, matched by any of `identifier`, `platformName`, `deviceModelName`, `systemVersion` (values from `supportedOverrides.renderDestinations`). Unset fields aren't constrained; first match wins. No match → automatic destination plus a message in `errors` |
| `previewVariantOverrides` | object | No | Variant group name → variant name, from `supportedPreviewVariantOverrides` (e.g. color scheme, dynamic type). *Xcode 27.3:* multi-select groups take a list of names; child groups apply only while their parent variant is selected |
| `displayMode` | string | No | *Xcode 27.2.* `static` (default) or `interactive`, from `supportedOverrides.displayModes` |
| `snapshotDelay` | integer | No | *Xcode 27.2.* Seconds an interactive preview runs before the snapshot. Must be ≥ 0 and less than `timeout` |
| `timeout` | integer | No | Max wait time in seconds. Default: 120 |

**Example:**
```
RenderPreview(
  sourceFilePath: "MyApp/Sources/Views/ProfileView.swift",
  previewLocalizationOverride: "ja",
  previewCanvasControlOverrides: { timelineIndex: 2 }
)
```

### RunCodeSnippet

> Renamed from `ExecuteSnippet` in Xcode 27, and gained a required `purpose` parameter.

Builds and runs a code snippet in the context of a specific source file and waits for the result. The snippet has access to all declarations in that file, including `fileprivate` ones. Output comes from `print` statements. Only works with source files in targets that build apps, frameworks, libraries, or CLI executables.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `codeSnippet` | string | Yes | Swift code to execute |
| `sourceFilePath` | string | Yes | Project-relative path to the context file |
| `purpose` | string | Yes | Short human-readable description of why the snippet is being run (avoid the word "test" — this isn't related to testing) |
| `timeout` | integer | No | Max wait time in seconds. Default: 600 |

**Example:**
```
RunCodeSnippet(
  tabIdentifier: "...",
  sourceFilePath: "MyApp/Sources/Models/User.swift",
  codeSnippet: "let user = User(name: \"Test\")\nprint(user)",
  purpose: "Inspect the default User description"
)
```

### InvokeDebuggerCommand

Sends an lldb command to Xcode's active debugging session and returns the output. The process must already be running with the debugger attached (e.g. via `RunProject(attachDebugger: true)`). The command runs in the same lldb session as Xcode's debug console. Start a debug session with `process status` unless you already know whether the process is stopped — expressions and other commands require a stopped process.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `command` | string | Yes | lldb command (e.g. `bt`, `po self`, `breakpoint set -n viewDidLoad`, `continue`, `thread step-over`, `frame variable`). *Xcode 27.2:* prefer `p`/`v` over `po`/`expression` |
| `timeout` | integer | No | Max seconds to wait. Default: `30` (increase for commands that resume execution, like `continue`) |

**Example:**
```
InvokeDebuggerCommand(tabIdentifier: "...", command: "po self.viewModel")
```

---

## Testing

### XcodeListTestPlans

Lists the test plans of the active scheme and identifies the active one. All testing tools (`GetTestList`, `RunAllTests`, `RunSomeTests`) and build-for-testing operate on the active plan. If the scheme hasn't been upgraded to test plans, `usesTestPlans` is `false` and `testPlans` is empty. Inline results are capped at 100 (active plan first); the full list goes to `fullTestPlanListPath`.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |

**Example:**
```
XcodeListTestPlans(tabIdentifier: "...")
```

### XcodeSwitchTestPlan

Changes the active test plan of the active scheme — the same persistent change as picking a plan in Xcode's test plan picker. Discover names with `XcodeListTestPlans`; when two plans share a name, pass the reported `path` (or an unambiguous trailing portion of it).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `testPlanName` | string | Yes | Plan name, or its path when the name is ambiguous |

**Example:**
```
XcodeSwitchTestPlan(tabIdentifier: "...", testPlanName: "UnitTests")
```

### GetTestList

Gets all available tests from the active scheme's active test plan. Results are limited to 100 tests. The complete list is written to `fullTestListPath` in grep-friendly format — use grep with keys like `TEST_TARGET`, `TEST_IDENTIFIER`, or `TEST_FILE_PATH` to find specific tests.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |

**Example:**
```
GetTestList(tabIdentifier: "...")
```

### RunAllTests

Runs every test in the active scheme's active test plan. Alongside the per-test results the output carries paths for anything truncated: `fullSummaryPath`, `fullConsoleLogsPath` (everything `print`/`NSLog` emitted during build and run), and `xcresultBundlePath` — the `.xcresult` bundle for `xcresulttool`, or `xccov` when coverage is enabled.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |

**Example:**
```
RunAllTests(tabIdentifier: "...")
```

### RunSomeTests

Runs specific tests by target and identifier. Use `GetTestList` first to discover available test identifiers. Output matches [`RunAllTests`](#runalltests), including `xcresultBundlePath`.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `tests` | array | Yes | Array of test specifiers (see below) |

Each test specifier object:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `targetName` | string | Yes | Test target name |
| `testIdentifier` | string | Yes | Test identifier in XCTestIdentifier format |

**Example:**
```
RunSomeTests(
  tabIdentifier: "...",
  tests: [
    { "targetName": "MyAppTests", "testIdentifier": "MyAppTests/LoginTests/testValidLogin" }
  ]
)
```

### GetCodeCoverage

> New in Xcode 27.3.

Reports code coverage from the most recent test result in the workspace without running tests. Requires a prior test run and doesn't change any coverage setting. Coverage is on by default in test plans, so if there is no data, first check that the tests actually ran.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | Yes | Workspace tab identifier |
| `target` | string | No | Target to filter coverage to. Omitted or empty → all targets |
| `files` | string[] | No | Source files to filter to, as path suffixes |
| `symbols` | string[] | No | Type or function names, matched by substring against the fully-qualified function name |

The output has `overallCoverage` (line-coverage fraction, 0–1, over the returned scope), `totalFiles`, `summary`, `notFound`, `resultBundlePath` (the `.xcresult`), and `fullReportPath` — a file with per-file and per-function numbers.

**Example:**
```
GetCodeCoverage(tabIdentifier: "...", target: "MyApp", symbols: ["LoginViewModel"])
```

---

## Devices and Simulators

Tools for driving a simulator or physical device — booting it, installing and launching the app, and synthesizing UI events. Sessions are expensive to keep open: start one early (in parallel with other work) and always close it with `DeviceInteractionEndSession` when done.

> **Xcode 27.3:** the schemas of `DeviceInteractionStartSession`, `DeviceInteractionStartWorkspaceSession`, and `DeviceInteractionSynthesize` describe simulators only: physical-device wording and ECID matching are gone, and `deviceIsSimulator` is removed from the session output. See [Xcode 27.3](../CHANGELOG.md#xcode-273).

### DeviceInteractionStartSession

Prepares a runtime for device interaction **without** a workspace — finds and, if necessary, boots the target device. Call this as early as possible if device interaction will be needed. This session cannot build or install the project; use `DeviceInteractionStartWorkspaceSession` for that.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `sessionIdentifier` | string | Yes | Unique, human-friendly session name in Title Case (e.g. "Verify Login Flow"), used in logs and UI |
| `deviceIdentifier` | string | Yes | UUID/ECID/name/OS version/type to match against — the best candidate is selected. *Xcode 27.3:* UUID/name/OS version/type of the simulator; no ECID |

**Example:**
```
DeviceInteractionStartSession(deviceIdentifier: "iPhone 17 Pro", sessionIdentifier: "Verify Login Flow")
```

### DeviceInteractionStartWorkspaceSession

Prepares a runtime for device interaction **with** a workspace. Same as `DeviceInteractionStartSession`, but bound to the workspace: it only offers devices the active scheme can run on, and enables installing & running the project via `DeviceInteractionInstallAndRun`. Do not call it if the app doesn't need to be built and installed on a device.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `sessionIdentifier` | string | Yes | Unique, human-friendly session name in Title Case (e.g. "Verify Login Flow"), used in logs and UI |
| `deviceIdentifier` | string | No | UUID/ECID/name/OS version/type to match against — the best candidate is selected. *Xcode 27.3:* UUID/name/OS version/type of the simulator; no ECID |

**Example:**
```
DeviceInteractionStartWorkspaceSession(sessionIdentifier: "Verify Login Flow")
```

### DeviceInteractionInstallAndRun

Builds, installs, and starts the app on the currently targeted device. Call again whenever you modify the project, change the target device, or lose the debug session and need fresh logs.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `interactionSessionKey` | string | Yes | Session key from `DeviceInteractionStartWorkspaceSession` |
| `commandLineArguments` | string[] | No | Launch arguments; may include `$(inherited)` for scheme-provided arguments |
| `environmentVariables` | object | No | Launch environment variables; may include `$(inherited)` as a key for scheme-provided variables |

**Example:**
```
DeviceInteractionInstallAndRun(interactionSessionKey: "...")
```

### DeviceInteractionSynthesize

Synthesizes device events — tap, swipe, type, button press, orientation change, and (*Xcode 27.3*) hinge angle in degrees on foldable devices — and captures the resulting screenshot and UI hierarchy. Always derive coordinates from the latest hierarchy dump; never guess positions from a screenshot alone.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `interactSessionKey` | string | Yes | Session key from `DeviceInteractionStartSession` or `DeviceInteractionStartWorkspaceSession` |
| `interactionCommand` | string | Yes | Interaction command to run (e.g. `t 100 200` to tap at that point) |
| `activationBundleId` | string | No | Bundle identifier of the app to activate before running the interaction |

**Example:**
```
DeviceInteractionSynthesize(interactSessionKey: "...", interactionCommand: "t 100 200")
```

### DeviceInteractionEndSession

Closes a session opened with `DeviceInteractionStartSession` or `DeviceInteractionStartWorkspaceSession`. Always call this once interaction is finished — keeping a session alive is expensive and affects the user-facing UI.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `interactionSessionKey` | string | Yes | Session key to close |

**Example:**
```
DeviceInteractionEndSession(interactionSessionKey: "...")
```

---

## Localization

> **Note:** These tools require activating the corresponding `xcode-integration:translation` (for `StringCatalogTranslationContext`/`StringCatalogWriteTranslation`) or `xcode-integration:translation-coordinator` (for `LocalizationPlanner`, and before 27.3 also `StringCatalogRead`) skill before use.

### LocalizationPlanner

Ensures the project is in a state where translations can be added for a locale. Call this every time you're asked to add a language to the project, or to localize an entire project.

> **Xcode 27.3:** `targetLocaleIdentifier` is replaced by an optional `targetLocaleIdentifiers` array. Omit it to only build, sync every String Catalog, and create missing ones. The output drops `nextStep` and adds `localizableFiles` — every localizable file with its targets, grouped by project.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `targetLocaleIdentifier` | string | Yes | Locale identifier to prepare the project for. *Removed in Xcode 27.3* |
| `targetLocaleIdentifiers` | string[] | No | *Xcode 27.3.* Locale identifiers to add to the project |

**Example:**
```
LocalizationPlanner(tabIdentifier: "...", targetLocaleIdentifier: "de")

// Xcode 27.3
LocalizationPlanner(tabIdentifier: "...", targetLocaleIdentifiers: ["de", "fr"])
```

### StringCatalogRead

Returns string keys grouped by translation state for a locale in a String Catalog.

> **Xcode 27.3:** returns the keys matching one `query` bucket instead, paginated; omit `query` to list every key. The output is `stringKeys`, `total`, `returnedCount`, and `nextOffset` — keep requesting pages while `nextOffset` is present. The per-state counts moved to [`LocalizationStatus`](#localizationstatus). Buckets:
> - `translation.` — `new`, `needs_review`, `translated`, `machine_translated`, `do_not_translate`; need a `locale`
> - `extraction.` — `extracted`, `manual`, `stale`; ignore `locale`
> - `validation.` — `has_issues`, `no_issues`; need a `locale`

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `filePath` | string | Yes | Path to the String Catalog |
| `targetLocaleIdentifier` | string | Yes | Locale identifier to check translations for. *Removed in Xcode 27.3* |
| `requestedState` | string | No | Translation state to retrieve keys for. *Removed in Xcode 27.3* |
| `query` | string | No | *Xcode 27.3.* Bucket of keys to list, e.g. `translation.new` |
| `locale` | string | No | *Xcode 27.3.* Locale identifier to list keys for |
| `offset` | integer | No | Number of keys to skip before returning results |
| `keyLimit` | integer | No | Maximum number of keys to return |

**Example:**
```
StringCatalogRead(
  tabIdentifier: "...",
  filePath: "MyApp/Resources/Localizable.xcstrings",
  targetLocaleIdentifier: "de"
)
```

### StringCatalogTranslationContext

> Named `StringCatalogContext` before Xcode 27.3.

Returns context and the source-language value for a string key — the text (`sourceValues`) that needs to be translated.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `filePath` | string | Yes | Path to the String Catalog |
| `stringKey` | string | Yes | String key to get context for |
| `targetLocaleIdentifier` | string | Yes | Locale identifier to translate into |

**Example:**
```
StringCatalogTranslationContext(
  tabIdentifier: "...",
  filePath: "MyApp/Resources/Localizable.xcstrings",
  stringKey: "welcome_message",
  targetLocaleIdentifier: "de"
)
```

### StringCatalogWriteTranslation

> Named `StringCatalogEdit` before Xcode 27.3.

Inserts a translation for a locale into a String Catalog — a simple string, a template with plural/format substitutions, a top-level plural/device/width variation structure, or a string set.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `filePath` | string | Yes | Path to the String Catalog |
| `stringKey` | string | Yes | String key to translate |
| `targetLocaleIdentifier` | string | Yes | Locale identifier to insert the translation for |
| `translation` | string | No | Simple translation for non-varied strings |
| `templateTranslation` | object | No | Template + substitutions (for strings varied by plural/format) |
| `variationTranslation` | object | No | Top-level plural/device/width variation structure |
| `stringSetTranslation` | string[] | No | Translated values for string sets |

**Example:**
```
StringCatalogWriteTranslation(
  tabIdentifier: "...",
  filePath: "MyApp/Resources/Localizable.xcstrings",
  stringKey: "welcome_message",
  targetLocaleIdentifier: "de",
  translation: "Willkommen"
)
```

### LocalizationStatus

> New in Xcode 27.3.

Reports how much and what localization work is left, as counts only. The bucket labels in the output can be passed verbatim as `query` to [`StringCatalogRead`](#stringcatalogread). The output also lists the development locale and all locales of each project.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | Yes | Workspace tab identifier |
| `queryKind` | string | Yes | `translation` (progress per language), `extraction` (managed automatically or manually), or `validation` (errors and warnings) |
| `filePath` | string | No | Path to a String Catalog. Omitted → every String Catalog in the workspace |
| `locale` | string | No | Locale identifier to narrow the report to |

**Example:**
```
LocalizationStatus(tabIdentifier: "...", queryKind: "translation", locale: "de")
```

### StringCatalogReadMetadata

> New in Xcode 27.3.

Returns general information about strings in a String Catalog: source values, comment, extraction state, generated Swift symbol, usage locations, and validation issues. Keys the catalog doesn't contain are returned in `unresolvedKeys`. For translating, use [`StringCatalogTranslationContext`](#stringcatalogtranslationcontext) instead.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | Yes | Workspace tab identifier |
| `filePath` | string | Yes | Path to the String Catalog |
| `stringKeys` | string[] | Yes | Keys to report on, at most 50 |
| `locale` | string | No | Locale to report the existing translation and its state for |

**Example:**
```
StringCatalogReadMetadata(
  tabIdentifier: "...",
  filePath: "MyApp/Resources/Localizable.xcstrings",
  stringKeys: ["welcome_message"],
  locale: "de"
)
```

### StringCatalogWriteStrings

> New in Xcode 27.3.

Adds manual strings to a String Catalog, changes the metadata of existing strings, and removes strings. Strings used in code get into the catalog by building the project, so only add strings that code doesn't provide. Never writes translations or variations — use [`StringCatalogWriteTranslation`](#stringcatalogwritetranslation) for those. Up to 50 keys per call across `strings` and `remove`.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | Yes | Workspace tab identifier |
| `filePath` | string | Yes | Path to the String Catalog |
| `strings` | array | No | Strings to add or change (see below). Absent fields are left untouched |
| `remove` | string[] | No | Keys to remove together with all their translations. Only manual and stale strings can be removed |

Each `strings` object:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `key` | string | Yes | Key of the string. Curly quotes and apostrophes must be escaped |
| `sourceValue` | string | No | Source value, if it differs from the key. Plain text without variations |
| `comment` | string | No | Comment for translators. A comment provided by source code can't be changed |
| `managementState` | string | No | `manual` or `automatic` (kept in sync with source code) |
| `generateSymbol` | boolean | No | Whether the string generates a Swift symbol. Manual strings only |
| `shouldTranslate` | boolean | No | `false` marks the string as "Don't translate" |
| `reviewState` | array | No | `{locale, needsReview}` entries marking translations as needing review or reviewed |

The output has `counts`, per-string `results` (`added`, `updated`, `removed`, or `blocked`, with anything in `notApplied`), and any `newValidationIssues`.

**Example:**
```
StringCatalogWriteStrings(
  tabIdentifier: "...",
  filePath: "MyApp/Resources/Localizable.xcstrings",
  strings: [{ key: "welcome_message", sourceValue: "Welcome", comment: "Title of the first screen" }]
)
```

---

## Crashes and Performance

Tools for querying Apple's crash reporting and field performance data for a shipped app. `bundle_id` and `platform` auto-resolve from the active scheme/run destination when omitted.

### GetTopCrashIssues

Returns the top crash signatures for an app over the last 14 days, sorted by the number of unique devices affected. Use this to identify and prioritize the most impactful crashes.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `bundle_id` | string | No | App bundle identifier (case-sensitive). Auto-resolved from the active scheme's target if omitted |
| `platform` | string | No | `iOS`, `macOS`, `watchOS`, `tvOS`, or `visionOS`. Auto-resolved from the active run destination if omitted |
| `app_version` | string | No | Filter to a specific version (e.g. `4.6`). Returns all versions if omitted |
| `is_beta` | boolean | No | TestFlight (`true`) or App Store (`false`) data. Both channels if omitted |
| `count` | integer | No | Number of signatures to return. Use `1` for "top crash" (singular). Default: `5` |

**Example:**
```
GetTopCrashIssues(tabIdentifier: "...", count: 1)
```

### GetCrashIssueLogs

Gets detailed crash logs, expert triage knowledge, and actionable recommendations for a specific crash signature. Use after `GetTopCrashIssues` to drill into a signature.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `signature_name` | string | Yes | Human-readable crash signature name from `GetTopCrashIssues` |
| `bundle_id` | string | No | App bundle identifier (case-sensitive). Auto-resolved if omitted |
| `platform` | string | No | Platform to query. Auto-resolved if omitted |
| `app_version` | string | No | Filter to a specific version. Returns all versions if omitted |
| `is_beta` | boolean | No | TestFlight (`true`) or App Store (`false`) data. Both channels if omitted |

**Example:**
```
GetCrashIssueLogs(tabIdentifier: "...", signature_name: "SIGABRT in UIViewController.viewDidLoad")
```

### GetTopFieldPerformanceIssues

Analyzes app performance and identifies regressions across diagnostic types — app launches, hangs, disk writes, or energy usage — using Apple's field report data.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `diagnostic_type` | string | Yes | `launches`, `hangs`, `diskwrites`, or `energy` |
| `bundle_id` | string | No | App bundle identifier (case-sensitive). Auto-resolved if omitted |
| `platform` | string | No | Platform to query (supported values depend on diagnostic type). Auto-resolved if omitted |
| `app_version` | string | No | App version (e.g. `4.6`). Lists available versions if omitted |
| `is_beta` | boolean | No | TestFlight (`true`) or App Store (`false`) data. Auto-detected from the version when possible |

**Example:**
```
GetTopFieldPerformanceIssues(tabIdentifier: "...", diagnostic_type: "hangs")
```

### GetFieldPerformanceIssueLogs

Gets detailed logs, performance data (stack traces, timeline data), and triage guidance for a specific field performance issue. Use after `GetTopFieldPerformanceIssues` to drill into a signature.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `tabIdentifier` | string | No | Workspace tab identifier |
| `app_version` | string | Yes | App version (e.g. `13.14.0`) |
| `signature_name` | string | Yes | Human-readable signature name from `GetTopFieldPerformanceIssues` |
| `diagnostic_type` | string | Yes | `launches`, `hangs`, `diskwrites`, or `energy` |
| `bundle_id` | string | No | App bundle identifier (case-sensitive). Auto-resolved if omitted |
| `platform` | string | No | Platform to query. Auto-resolved if omitted |
| `is_beta` | boolean | No | TestFlight (`true`) or App Store (`false`) data. Auto-detected from the version when possible |

**Example:**
```
GetFieldPerformanceIssueLogs(
  tabIdentifier: "...",
  app_version: "13.14.0",
  signature_name: "Slow launch on iPhone 13",
  diagnostic_type: "launches"
)
```

---

## Documentation

### DocumentationSearch

> **Status in Xcode 27:** gated on the local `com.apple.MobileAsset.AppleDeveloperDocumentation` asset (visible under Settings → Components → Downloads) — until it finishes downloading/indexing, the tool returns `Tool 'DocumentationSearch' is not enabled.` The gate also hides it from `tools/list`, so a standard MCP client can't discover it at all: on a fresh Xcode 27 install the headless server listed 53 tools without it, and after the documentation finished downloading the same server listed 54 with it. Once the asset is in place it's listed normally by both the windowed and headless servers and calls return real results. Xcode's own built-in chat knows the tool by name independently of `tools/list` (via a `MCPTool_DocumentationSearch` flag in its system prompt template).

Searches Apple Developer Documentation using semantic matching. Useful for looking up APIs, frameworks, and usage patterns.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `query` | string | Yes | Search query |
| `frameworks` | string[] | No | Limit search to specific frameworks. Searches all if omitted |

**Example:**
```
DocumentationSearch(query: "URLSession background download")
```
