# Proread Homebrew tap

```
brew install --cask proread/tap/proread
```

Installs [Proread](https://proread.ai), a local-first reader for macOS where your
terminal agent answers questions about what you're reading. Source:
[proread/reader](https://github.com/proread/reader).

Proread isn't notarized by Apple yet, so the cask removes macOS's quarantine flag
from Proread.app after installing. Installing from this tap means trusting it
instead of Apple's notarization.
