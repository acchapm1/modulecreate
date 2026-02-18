# TODO: Convert create_module to Go

## Overview
Convert the Python `create_module.py` script to a Go CLI application for generating Lua module files for Lmod on HPC clusters. The Go version will provide a portable binary and use XDG-compliant configuration paths.

---

## 1. Project Initialization

- [ ] Initialize Go module: `go mod github.com/asu-rdc/create_module`
- [ ] Create directory structure:
  ```
  create_module/
  ├── cmd/
  │   └── create_module/
  │       └── main.go
  ├── internal/
  │   ├── config/
  │   │   └── config.go
  │   ├── module/
  │   │   └── module.go
  │   ├── template/
  │   │   └── template.go
  │   └── user/
  │       └── user.go
  ├── pkg/
  │   └── version/
  │       └── version.go
  ├── configs/
  │   └── default_config.yml
  └── Makefile
  ```

---

## 2. Configuration Package (`internal/config/config.go`)

- [ ] Define config struct with fields:
  ```go
  type Config struct {
      OutputDir       string   `yaml:"output_dir"`
      Domain          string   `yaml:"domain"`
      TemplateDir     string   `yaml:"template_dir"`
      Editor          string   `yaml:"editor"`
      PrivilegedUsers []string `yaml:"privileged_users"`
  }
  ```
- [ ] Implement `Load()` function to read from `~/.config/createmodule/config.yml`
- [ ] Implement `Save()` function to write default config if file doesn't exist
- [ ] Implement `GetConfigPath()` returning `~/.config/createmodule/`
- [ ] Set sensible defaults:
  - `output_dir`: `/packages/modulefiles/apps`
  - `domain`: `asu.edu`
  - `template_dir`: `~/.config/createmodule/templates/`
  - `editor`: `vim`
  - `privileged_users`: `["root", "software"]`
- [ ] Add `--config` flag to specify alternate config file location

---

## 3. Template Package (`internal/template/template.go`)

- [ ] Define template struct with placeholder constants:
  ```go
  const (
      PlaceholderName        = "{{name}}"
      PlaceholderVersion     = "{{version}}"
      PlaceholderDescription = "{{description}}"
      PlaceholderURL         = "{{url}}"
      PlaceholderAdmin       = "{{admin}}"
      PlaceholderAsurite     = "{{asurite}}"
      PlaceholderDate        = "{{date}}"
  )
  ```
- [ ] Implement `LoadTemplate(name string)` to read from `~/.config/createmodule/templates/`
- [ ] Implement `ReplacePlaceholders(template string, data *ModuleData) string`
- [ ] Implement `ListTemplates()` to show available templates
- [ ] Create default template file at `~/.config/createmodule/templates/default.tmpl` on first run
- [ ] Add `--template` flag to specify which template to use

---

## 4. User Package (`internal/user/user.go`)

- [ ] Implement `GetCurrentUser()` to get current username (os/user package)
- [ ] Implement `GetUserDetails(username string, privilegedUsers []string)` returning:
  - Username
  - Full name (from system user info)
  - Email (username + domain)
- [ ] Handle privileged users by prompting for alternate username
- [ ] Implement `PromptUsername()` for interactive input when running as privileged user

---

## 5. Module Package (`internal/module/module.go`)

- [ ] Define Module struct:
  ```go
  type Module struct {
      Name        string
      Version     string
      Description string
      URL         string
      Admin       string
      Email       string
      Date        string
  }
  ```
- [ ] Implement `Create(module *Module, config *config.Config) error`
- [ ] Implement `GenerateOutputPath(module *Module, config *config.Config) string`
- [ ] Implement `WriteModuleFile(path string, content string) error`
- [ ] Implement `FormatDescription(desc string, width int) string` (text wrapping)

---

## 6. CLI Implementation (`cmd/create_module/main.go`)

- [ ] Use `cobra` for CLI framework (or `flag` package for simpler approach)
- [ ] Define flags matching Python version:
  - `-n, --name` - Module name
  - `-v, --version` - Module version
  - `-d, --desc` - Short description
  - `-u, --url` - Software homepage URL
  - `-a, --asurite` - Creator username
  - `-o, --output-dir` - Output directory
  - `--domain` - Email domain
  - `-e, --edit` - Open in editor after creation
  - `-t, --template` - Template name to use
  - `--config` - Alternate config file path
- [ ] Implement interactive prompts for missing required fields
- [ ] Add `version` subcommand
- [ ] Add `config` subcommand:
  - `config show` - Display current configuration
  - `config edit` - Open config in editor
  - `config init` - Create default config and templates

---

## 7. Interactive Input Handling

- [ ] Use `bufio.NewReader(os.Stdin)` for reading user input
- [ ] Prompt for missing required fields:
  - Name (required)
  - Version (required)
  - Description (required)
  - URL (optional, default to empty)
- [ ] Ask about editing file after creation if `--edit` not specified

---

## 8. Build and Distribution

- [ ] Create `Makefile` with targets:
  ```makefile
  build:
      go build -o bin/create_module ./cmd/create_module
  
  install:
      go install ./cmd/create_module
  
  clean:
      rm -rf bin/
  
  test:
      go test ./... -v
  
  lint:
      golangci-lint run
  ```
- [ ] Add `.goreleaser.yml` for multi-platform builds:
  - Linux (amd64, arm64)
  - macOS (amd64, arm64)
- [ ] Build static binary with `-ldflags "-s -w"` for smaller size

---

## 9. Testing

- [ ] Create `internal/config/config_test.go`
- [ ] Create `internal/template/template_test.go`
- [ ] Create `internal/module/module_test.go`
- [ ] Create `internal/user/user_test.go`
- [ ] Add integration tests in `tests/`

---

## 10. Documentation

- [ ] Update `README.md` with:
  - Installation instructions
  - Configuration options
  - Usage examples
  - Template customization guide
- [ ] Add man page generation (cobra can generate)
- [ ] Add shell completion scripts (bash, zsh, fish)

---

## 11. Configuration File Format (`~/.config/createmodule/config.yml`)

```yaml
# Default output directory for module files
output_dir: /packages/modulefiles/apps

# Email domain for module creators
domain: asu.edu

# Directory containing module templates
template_dir: ~/.config/createmodule/templates

# Default editor for post-creation editing
editor: vim

# Users that should be prompted for personal username
privileged_users:
  - root
  - software
```

---

## 12. Default Template (`~/.config/createmodule/templates/default.tmpl`)

Copy the existing `module.tmpl` content. Support multiple templates by allowing users to add additional `.tmpl` files.

---

## Dependencies

```go
// go.mod
require (
    github.com/spf13/cobra v1.8.0      // CLI framework
    gopkg.in/yaml.v3 v3.0.1            // YAML parsing
)
```

---

## Implementation Order

1. Project setup + go mod init
2. Config package (load/save defaults)
3. Template package (load/replace)
4. User package (get user details)
5. Module package (create/write files)
6. CLI wiring (flags + interactive)
7. Testing
8. Build/install targets
9. Documentation
