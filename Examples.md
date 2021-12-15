## Example Manifest
```yaml
include:
  - file: settings.json
exclude:
  - file: gitignore
destination: ~/.config/foo
```

## Multi-platform Manifest
```yaml
include:
  - file: settings.json
windows:
  - destination: %appdata%/foo
macos:
  - destination: ~/Library/Application Support/foo
linux:
  - destination: ~/.config/foo
```