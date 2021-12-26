## Example Manifest
```yaml
include:
  - path: settings.json
exclude:
  - path: gitignore
destination: ~/.config/foo
```

## Multi-platform Manifest
```yaml
include:
  - path: settings.json
windows:
  - destination: %appdata%/foo
macos:
  - destination: ~/Library/Application Support/foo
linux:
  - destination: ~/.config/foo
```