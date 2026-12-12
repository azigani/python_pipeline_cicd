# Act

Act is a command-line runner for GitHub Actions: <https://github.com/nektos/act>.

Install with:

```bash
curl https://raw.githubusercontent.com/nektos/act/master/install.sh | sudo bash
```

Run the CI workflow locally:

```bash
act push --platform ubuntu-latest=mcr.microsoft.com/devcontainers/python:1-3.12-bookworm
```
