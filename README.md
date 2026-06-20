# setup-moon

GitHub Action to install the [Moon](https://moonrepo.dev) task runner.

## Usage

```yaml
steps:
  - uses: dbrrt/setup-moon@v1

  - run: moon run myapp:build
```

### Pin a specific version

```yaml
steps:
  - uses: dbrrt/setup-moon@v1
    with:
      version: '1.30.0'
```

## Inputs

| Input     | Description                        | Default  |
|-----------|------------------------------------|----------|
| `version` | Moon version to install            | `latest` |
