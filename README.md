# amichne/homebrew-tap

Homebrew packages for tools published by [amichne](https://github.com/amichne).

| Install | Platforms | Source |
| --- | --- | --- |
| `brew install amichne/tap/git-attributed` | macOS and Linux | [amichne/attributed](https://github.com/amichne/attributed) |
| `brew install amichne/tap/kast`, then `kast install` | macOS on Apple silicon | [amichne/kast](https://github.com/amichne/kast) |

Each project generates its own file. Change the project, not the files in this tap:

- `Casks/git-attributed.rb`: GoReleaser writes it from the project's `.goreleaser.yaml`.
- `Formula/kast.rb`: the [bootstrap release](https://github.com/amichne/kast/blob/main/docs/development.md#bootstrap-release) of Kast renders it.

## Mirrors

`git-attributed` downloads one release archive, pinned by SHA-256. To install without reaching GitHub, mirror this repository and the project's release downloads, then:

```bash
brew tap amichne/tap https://git.example.internal/mirrors/amichne/homebrew-tap.git
export HOMEBREW_GIT_ATTRIBUTED_URL_ROOT=https://artifacts.example.internal/github-releases/amichne/attributed/releases/download
brew install amichne/tap/git-attributed
```

See [installing through a Homebrew mirror](https://attributed.mintlify.app/#install-through-a-homebrew-mirror).
