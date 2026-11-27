# amichne/homebrew-tap

Homebrew casks for tools published by [amichne](https://github.com/amichne), on macOS and Linux.

```bash
brew install amichne/tap/git-attributed
```

| Cask | Source |
| --- | --- |
| `git-attributed` | [amichne/attributed](https://github.com/amichne/attributed) |

Each project's release workflow generates its cask with GoReleaser. Change the project's `.goreleaser.yaml`, not the files in this tap.

## Mirrors

`git-attributed` downloads one release archive, pinned by SHA-256. To install without reaching GitHub, mirror this repository and the project's release downloads, then:

```bash
brew tap amichne/tap https://git.example.internal/mirrors/amichne/homebrew-tap.git
export HOMEBREW_GIT_ATTRIBUTED_URL_ROOT=https://artifacts.example.internal/github-releases/amichne/attributed/releases/download
brew install amichne/tap/git-attributed
```

See [installing through a Homebrew mirror](https://attributed.mintlify.app/#install-through-a-homebrew-mirror).
