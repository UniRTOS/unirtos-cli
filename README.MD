# UniRTOS CLI User Guide

English | [中文](https://github.com/UniRTOS/unirtos-cli/blob/master/README.zh.md)

**Version:** unirtos-cli v1.0.20+
**Supported platforms:** Windows / Linux / macOS (the current compilation toolchain supports Windows only)

---

## 1. Prerequisites

Before using unirtos-cli, make sure the following tools are installed and available in the system `PATH`:

| Tool | Description | Minimum version |
|------|-------------|-----------------|
| **Python** | Runs the CLI itself | 3.9+ |
| **Git** | Downloads SDK and library source code | 2.40+ |
| **UniRTOS toolchain** | Provides the `unirtos` command used for compilation | 1.0.5+ |

Verify the installation:

```bash
python --version    # or python3 --version
git --version
unirtos --version
```

---

## 2. Installation

```bash
pip install unirtos-cli
```

After installation, the `unirtos-cli` command is available globally in the terminal.

Upgrade to the latest version:

```bash
pip install --upgrade unirtos-cli
```

---

## 3. Quick Start

```bash
# 1. Create and enter a project directory
unirtos-cli new unirtos-app
cd unirtos-app

# 2. Edit env_config.json (see Section 4)

# 3. Download the SDK and dependent libraries
unirtos-cli env-setup

# 4. Build
unirtos-cli build
```

After `env-setup` completes, an `<app-name>.code-workspace` file is automatically generated in the application root. It can open the application, SDK, and dependent library code in VS Code.

Build output is written by default to `qos_build/release/<version>/` under the project directory.

---

## 4. Configuration File (`env_config.json`)

`env_config.json` is the main configuration file in the project root. The `new` command creates a template, and the user fills in values such as the module name. When creating a project from the template, `sdk.version` is automatically set to the latest available SDK version.

### Recommended fields

Most users only need to maintain these fields:

- `build.module`: target module/model
- `build.version`: target firmware version
- `build.jobs`: number of parallel build jobs
- `sdk.version`: SDK version
- `libraries.list[].name` / `libraries.list[].version`: library name and version

### Switch the Git repository mirror

Use the global command:

```bash
unirtos-cli git-mirror [<mirror>]
```

- `<mirror>` can be `github` or `gitee`.
- Omit `<mirror>` to query the current configuration.
- If no mirror has been configured, the default is `github`.

### Complete example

```json
{
  "unirtos_root": "",
  "build": {
    "module": "EG800ZCN_LA",
    "version": "EG800ZCNLAR01A01_BETA_OCPU_20260513",
    "jobs": 8
  },
  "sdk": {
    "version": "1.0.0"
  },
  "libraries": {
    "list": [
      {
        "name": "lib-name",
        "version": "2.0.0"
      }
    ]
  }
}
```

### Field reference

#### Top-level fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `unirtos_root` | string | No | Absolute path of the global UniRTOS storage root. When empty, the default is `~/.unirtos` on Linux/macOS or `C:\Users\<username>\.unirtos` on Windows. |

#### `build` object

Controls the behavior of `unirtos-cli build`. CLI arguments can override every field.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `module` | string | **Yes** | SDK module/hardware platform name, for example `EG800ZCN_LA`. Corresponds to the `unirtos make --project` argument. |
| `version` | string | No | Firmware version string, for example `EG800ZCNLAR01A01_BETA_OCPU_20260513`. When empty, the application root directory name is used. Corresponds to `unirtos make --version`. |
| `jobs` | integer | No | Number of parallel build jobs. Defaults to `4`. It can be overridden temporarily with `-j`. |

#### `sdk` object

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `version` | string | **Yes** | SDK version to use, for example `1.0.0`. Template-based projects use the latest available version by default. `env-setup` maps this value to the Git tag `v<version>` (for example `v1.0.0`) when checking out and storing the source. |

#### `libraries` object

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `list` | array | No | List of dependent libraries. Each item contains `name` and `version`. Omit `list`, or set it to `[]`, when no external libraries are required. |

##### Library list item

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | **Yes** | Library name. It must match a directory name in the manifest repository. |
| `version` | string | **Yes** | Library version, for example `2.0.0`. |

---

## 5. Command Reference

### 5.1 `git-mirror` - Query or set the global mirror

```bash
unirtos-cli git-mirror [<mirror>]
```

| Argument | Default | Description |
|----------|---------|-------------|
| `mirror` | Omitted | Valid values: `github` or `gitee`. Omit it to query the current mirror. |

Examples:

```bash
# Query the current mirror
unirtos-cli git-mirror

# Switch to Gitee
unirtos-cli git-mirror gitee

# Switch back to GitHub
unirtos-cli git-mirror github
```

---

### 5.2 `new` - Create a new project

Creates a project in one of two modes:

1. Template mode (default): creates a project from `app-tmpl`.
2. Demo mode (`-r/--from-demo`): creates a project from a remote demo repository with the same name.

```bash
unirtos-cli new [-r] <project-name> [-v <version>] [-d <project-dir>] [-f]
```

| Argument | Default | Description |
|----------|---------|-------------|
| `project-name` | Required | Project name. Path separators are not allowed. |
| `-r`, `--from-demo` | Off | Create the project from a remote demo. |
| `-v`, `--version` | Omitted | Select a remote demo version (`1.0.0` or `v1.0.0`). Only valid with `-r`. If omitted, the latest version is selected. |
| `-d`, `--project-dir` | `.` (current directory) | Base directory. The final directory is `<project-dir>/<project-name>`. |
| `-f`, `--force` | Off | Force-update `<unirtos_root>/demos/manifests` before selecting the demo. Only valid with `-r`. |

Behavior:

- Template mode (without `-r`) writes the latest available SDK version to the new project's `env_config.json`.

Examples:

```bash
# Create from the template
unirtos-cli new unirtos-app

# Specify the project base directory
unirtos-cli new unirtos-app -d /path/to/workspace

# Create from a remote demo by name
unirtos-cli new -r demo_a

# Force-refresh the cached demo list
unirtos-cli new -r demo_a -d /path/to/workspace -f

# Create a specific remote demo version
unirtos-cli new -r demo_a -v 1.0.0
```

---

### 5.3 `env-setup` - Download the environment

Downloads the configured SDK version and all dependent libraries to the local storage directory.

```bash
unirtos-cli env-setup [-d <project-dir>]
```

| Argument | Default | Description |
|----------|---------|-------------|
| `-d`, `--project-dir` | `.` (current directory) | Project directory containing `env_config.json`. |

Example:

```bash
cd unirtos-app
unirtos-cli env-setup
```

---

### 5.4 `build` - Build the project

Calls the UniRTOS toolchain's `unirtos make` command to build the current external application in **SDK-driven** mode.

```bash
unirtos-cli build [-d <project-dir>] [-j <jobs>] [-m <module>] [-v <version>]
```

| Argument | Default | Priority | Description |
|----------|---------|----------|-------------|
| `-d`, `--project-dir` | `.` | - | Project directory. |
| `-j`, `--jobs` | `4` | CLI > `env_config.build.jobs` > `4` | Number of parallel build jobs. |
| `-m`, `--module` | `env_config.build.module` | CLI > `env_config.build.module` | Module name, for example `EG800ZCN_LA`. |
| `-v`, `--version` | Application root directory name | CLI > `env_config.build.version` > application root directory name | Firmware version string. |

Build output location:

```text
<project-dir>/qos_build/release/<version>/
```

Examples:

```bash
# Build with defaults from env_config.json
unirtos-cli build

# Override the module and job count
unirtos-cli build --module EG800ZCN_LA --jobs 8

# Specify a complete version string
unirtos-cli build -m EG800ZCN_LA -v EG800ZCNLAR01A01_BETA_OCPU_20260513
```

---

### 5.5 `clean` - Remove build output

Deletes all build output under the project directory (`qos_build/`).

```bash
unirtos-cli clean [-d <project-dir>]
```

| Argument | Default | Description |
|----------|---------|-------------|
| `-d`, `--project-dir` | `.` | Project directory. |

Example:

```bash
unirtos-cli clean
```

---

### 5.6 `menuconfig` - Open the configuration menu

Opens the kernel feature configuration interface.

```bash
unirtos-cli menuconfig [-d <project-dir>]
```

| Argument | Default | Description |
|----------|---------|-------------|
| `-d`, `--project-dir` | `.` (current directory) | Starting directory. The command searches upward for `env_config.json`. |

Examples:

```bash
# Run in the current project directory
unirtos-cli menuconfig

# Run in a specified project directory
unirtos-cli menuconfig -d /path/to/project
```

---

### 5.7 `version` - Show the CLI version

Prints the installed unirtos-cli version.

```bash
unirtos-cli version
```

Example output:

```text
unirtos-cli v1.0.20
```

---

### 5.8 `ls-sdk` - List SDK versions

Lists locally installed or remotely available SDK versions.

```bash
unirtos-cli ls-sdk [-r] [-f] [-j] [-d <project-dir>]
```

| Argument | Description |
|----------|-------------|
| `-l`, `--local` | List locally installed versions (**default**, can be omitted). |
| `-r`, `--remote` | List remotely available versions from the manifest repository. |
| `-f`, `--force` | Force-refresh the local manifest cache. The cache is normally reused for one hour. Only valid with `-r`. |
| `-j`, `--json-output` | Output JSON for script integration. |
| `-d`, `--project-dir` | Starting directory. The command searches upward for `env_config.json`. If found, it uses `unirtos_root`; otherwise it falls back to `~/.unirtos`. |

Examples:

```bash
# List locally installed SDK versions
unirtos-cli ls-sdk
# Output:
# Installed SDK versions:
#   - 1.0
#   - 1.1

# List remote SDK versions using the cache
unirtos-cli ls-sdk -r

# Force-refresh and list remote versions
unirtos-cli ls-sdk -r -f

# Output remote versions as JSON
unirtos-cli ls-sdk -r -j
# Output:
# {
#   "success": true,
#   "message": "Remote SDK versions fetched successfully",
#   "type": "sdk-remote",
#   "data": ["1.0", "1.1", "1.2"]
# }
```

Cache behavior: remote version queries cache the manifest repository at `<unirtos_root>/sdk/manifests/`, or `~/.unirtos/sdk/manifests/` when no application configuration is found. The cache is reused for one hour. Use `-f` to update it immediately.

---

### 5.9 `ls-libs` - List library versions

Lists locally installed or remotely available dependent libraries and versions.

```bash
unirtos-cli ls-libs [-r] [-f] [-j] [-d <project-dir>]
```

The arguments are the same as for `ls-sdk`.

`-d/--project-dir` searches upward for `env_config.json`. If found, it uses `unirtos_root`; otherwise it falls back to `~/.unirtos`.

Examples:

```bash
# List locally installed libraries
unirtos-cli ls-libs
# Output:
# Installed libraries:
#   component_a: 1.0.0, 2.0.0
#   component_b: 1.2.0

# List remote libraries and versions as JSON
unirtos-cli ls-libs -r -j
# Output:
# {
#   "success": true,
#   "message": "Remote library versions fetched successfully",
#   "type": "lib-remote",
#   "data": {
#     "component_a": ["1.0.0", "2.0.0"],
#     "component_b": ["1.2.0"]
#   }
# }
```

---

### 5.10 `ls-demos` - List demo versions

Lists remote demos and their versions.

```bash
unirtos-cli ls-demos [-f] [-j] [-d <project-dir>] [--wifi | --eigen]
```

| Argument | Description |
|----------|-------------|
| `-f`, `--force` | Force-update `<unirtos_root>/demos/manifests`, ignoring the one-hour update interval. |
| `-j`, `--json-output` | Output JSON. |
| `-d`, `--project-dir` | Starting directory. Searches upward for `env_config.json`; if found, uses `unirtos_root`; otherwise falls back to `~/.unirtos`. |
| `--wifi` | Only list demos tagged with the GitHub `wifi` topic. |
| `--eigen` | Only list demos tagged with the GitHub `eigen` topic. |

Examples:

```bash
# List demo versions from the local manifest cache
unirtos-cli ls-demos
# Output:
# Remote demos:
#   demo_a: 1.0.0
#   demo_b: 2.0.0

# Force-update the manifests and output JSON
unirtos-cli ls-demos -f -j
# Output:
# {
#   "success": true,
#   "message": "Demo versions fetched successfully",
#   "type": "demo-remote",
#   "data": {
#     "demo_a": ["1.0.0"],
#     "demo_b": ["2.0.0"]
#   }
# }

# List demos by topic
unirtos-cli ls-demos --wifi
unirtos-cli ls-demos --eigen
```

---

## 6. Template Application Integration and Build Configuration

This section explains how to adjust an application's `CMakeLists.txt` after generating a template project so that the SDK can identify and compile the application.

### 6.1 Minimum `CMakeLists.txt` integration

The generated `CMakeLists.txt` already satisfies the external application build contract. Usually, only these two points need attention:

1. Add source directories to `target_sources(...)`.
2. Add header directories to `target_include_directories(...)`.

The most common customization is to extend the source list. For example, after adding a `components/` directory:

```cmake
file(GLOB_RECURSE APP_SRC
  ${CMAKE_CURRENT_SOURCE_DIR}/main/src/*.c
  ${CMAKE_CURRENT_SOURCE_DIR}/components/**/*.c
)

target_sources(${target} PRIVATE ${APP_SRC})

target_include_directories(${target} PUBLIC
  ${CMAKE_CURRENT_SOURCE_DIR}/main/inc
  ${CMAKE_CURRENT_SOURCE_DIR}/components
)
```

If you add a submodule containing its own `CMakeLists.txt`, enable it from the top-level application `CMakeLists.txt`:

```cmake
add_subdirectory_if_exist(app_components)
```

### 6.2 Recommended workflow

```bash
# 1. Initialize a template project
unirtos-cli new unirtos-app
cd unirtos-app

# 2. Download the environment
unirtos-cli env-setup

# 3. Configure menuconfig if needed
unirtos-cli menuconfig

# 4. Write code and update CMakeLists.txt with source/header paths

# 5. Verify the build
unirtos-cli build
```

### 6.3 Common failure causes

1. New `.c` files are not added to `target_sources`, causing unresolved symbols at link time.
2. Header directories are not added to `target_include_directories`, causing headers to be unavailable during compilation.
3. Required low-level components were not enabled in menuconfig, making APIs or components unavailable.

---

## 7. Local Storage Layout

SDK and library source code is stored under `unirtos_root` (default: `~/.unirtos/`):

```text
~/.unirtos/
├── sdk/
│   ├── manifests/              <- SDK manifest Git repository
│   │   ├── .git/
│   │   ├── v1.0.0/
│   │   │   └── default.xml     <- project list for v1.0.0
│   │   └── v1.0.1/
│   │       └── default.xml
│   ├── v1.0.0/
│   │   ├── version.txt         <- contains "1.0.0"
│   │   └── ...                 <- SDK source repositories
│   └── v1.0.1/
│       ├── version.txt
│       └── ...
├── demos/
│   ├── manifests/              <- Demo manifest Git repository
│   ├── .git/
│   ├── demo_a/
│   │   └── v1.0.0/
│   │       └── default.xml
│   └── demo_b/
│       └── v2.0.0/
│           └── default.xml
└── libraries/
    ├── manifests/              <- Library manifest Git repository
    │   ├── .git/
    │   ├── component_a/
    │   │   ├── v1.0.0/
    │   │   │   └── default.xml
    │   │   └── v2.0.0/
    │   │       └── default.xml
    │   └── component_b/
    │       └── v1.2.0/
    │           └── default.xml
    ├── component_a/
    │   ├── v1.0.0/
    │   │   ├── version.txt     <- contains "1.0.0"
    │   │   └── ...
    │   └── v2.0.0/
    │       ├── version.txt
    │       └── ...
    └── component_b/
        └── v1.2.0/
            ├── version.txt
            └── ...
```

Version management: each version is stored independently and is never overwritten. To switch versions, change the version in `env_config.json` and run `env-setup` again.

---

## 8. Typical Workflows

### Scenario 1: Create a project and build it for the first time

```bash
# Step 1: Create the project
unirtos-cli new unirtos-app
cd unirtos-app

# Step 2: Configure env_config.json
# Required: build.module, sdk.version
# Optional: build.version, build.jobs, libraries.list

# Step 3: Download the SDK and libraries
unirtos-cli env-setup

# Step 4: Build
unirtos-cli build

# Output is written to ./qos_build/release/<version>/
```

### Scenario 2: Switch SDK versions

```bash
# 1. Change sdk.version in env_config.json, for example to "2.2.0"
# 2. Download the new version
unirtos-cli env-setup
# 3. Build again
unirtos-cli build
```

### Scenario 3: Query available versions and add a library

```bash
# See which libraries are available
unirtos-cli ls-libs -r

# Confirm a library's available versions in JSON
unirtos-cli ls-libs -r -j

# Add this to libraries.list in env_config.json:
# { "name": "component_b", "version": "1.2.0" }

# Download the new library
unirtos-cli env-setup

# Build again
unirtos-cli build
```

### Scenario 4: Create a project from a remote demo

```bash
# Create from a remote demo and select the latest version
unirtos-cli new -r demo_a

# Create a specific demo version
unirtos-cli new -r demo_a -v 1.0.0

# Enter the generated directory
cd demo_a-1.0.0

# Download the SDK and dependencies
unirtos-cli env-setup

# Build
unirtos-cli build
```

Notes:

1. `new -r` uses the cached `<unirtos_root>/demos/manifests` repository and updates it when required.
2. The target directory is always `<project-name>-<version>`, even when `-v` is omitted.
3. Add `-f` to force-refresh demo manifests:

   ```bash
   unirtos-cli new -r demo_a -f
   ```

### Scenario 5: Clean and rebuild

```bash
unirtos-cli clean
unirtos-cli build
```

---

## 9. Frequently Asked Questions

### Q1: `env-setup` reports "git not found"

**Cause:** Git is not installed or is not in `PATH`.

**Solution:** Install Git, verify that `git --version` works in the terminal, then retry.

---

### Q2: `build` reports "'unirtos' command not found"

**Cause:** The UniRTOS cross-compilation toolchain is not installed or not in `PATH`.

**Solution:** Install the official toolchain package, add its directory to `PATH`, reopen the terminal, and retry.

---

### Q3: `build` reports "SDK v2.1.0 not found"

**Cause:** `env-setup` has not been run, or `sdk.version` does not match the downloaded version.

**Solution:**

```bash
unirtos-cli env-setup
unirtos-cli build
```

---

### Q4: `ls-sdk` does not show a newly downloaded SDK version

**Cause:** `ls-sdk` defaults to local versions and reads `version.txt`. Use `-r` to list remote versions.

```bash
unirtos-cli ls-sdk        # locally installed versions
unirtos-cli ls-sdk -r     # remotely available versions
```

---

### Q5: The remote version list is not current

**Cause:** The manifest cache has not expired. It is refreshed once per hour by default.

**Solution:** Force-refresh it:

```bash
unirtos-cli ls-sdk -r -f
unirtos-cli ls-libs -r -f
unirtos-cli ls-demos -f
```

---

### Q6: How can multiple projects share one SDK?

The `unirtos_root` field controls the common storage location. It defaults to `~/.unirtos`. Multiple projects can leave it empty to share the default path. Different versions are stored independently. To isolate storage, set a different path:

```json
{
  "unirtos_root": "/opt/unirtos-workspace",
  ...
}
```

---

### Q7: How do I use the CLI in an offline environment?

On a connected machine, run `env-setup` once to download everything. Copy the complete `~/.unirtos/` directory to the same path on the offline machine. `env-setup` will then skip downloads when versions match, and `build` will work normally.
