# Zarf Homebrew Tap

Official Homebrew tap for [Zarf](https://zarf.dev/).

## Install Zarf

```sh
brew install --cask zarf-dev/tap/zarf
zarf version
```

For release candidates, use `brew install --cask zarf-dev/tap/zarf-rc`.
Stable, RC, and historical versions all install the `zarf` command; select one
linked installation at a time. Inspect command ownership when switching. Do not
use `--force` or `--overwrite` to replace an unrelated executable.

Historical `zarf@...` formulas remain available at their original versions, for example:

```sh
brew install --formula zarf-dev/tap/zarf@1.0.1
```

## Migrate an existing formula

The moving `zarf` and `zarf-rc` packages are now casks. Run `brew update` and
`brew upgrade --cask zarf-dev/tap/zarf` (or `zarf-rc`). The tap migration metadata
lets compatible Homebrew clients detect the transition. Some clients print
manual instructions; others install the cask and retain the old formula unlinked.
Inspect the result before removing a retained formula.

The commands below target Homebrew 7.0.19. Upgrade older clients first;
Homebrew 5.0.5 has a known same-tap migration failure. For a manual migration, first inspect installed records and command ownership:

```sh
brew list --formula --versions
brew list --cask --versions
command -v zarf
ls -l "$(command -v zarf)"
brew update
brew unlink --formula zarf
brew install --cask zarf-dev/tap/zarf
"$(brew --prefix)/bin/zarf" version
ls -l "$(brew --prefix)/bin/zarf"
```

The unlink/removal commands use the installed formula name because its fully
qualified recipe no longer exists after migration. Verify that its receipt is
from `zarf-dev/tap` before proceeding. Substitute `zarf-rc` in the package
arguments for the RC channel. If another Zarf
formula owns the command, unlink that specific formula first. If another Zarf
cask owns it, verify which channel you need before uninstalling that cask.
Keep the old formula keg until the replacement runs successfully. Then optionally:

```sh
brew uninstall --formula zarf
```

Use explicit `--formula` and `--cask` selectors because a residual formula and a
cask can share a token. `HOMEBREW_NO_AUTO_UPDATE=1` leaves tap metadata stale;
run an explicit `brew update` before migrating.

## Recovery and rollback

If cask installation fails, inspect `brew list --cask --versions` and uninstall
only the partial Zarf cask if Homebrew recorded it. Preserve unrelated commands.
A maintainer must restore the known-good formula recipe **and its prior migration
metadata** before clients can reliably relink or reinstall that formula. With
the old recipe available and retained keg present:

```sh
brew uninstall --cask zarf-dev/tap/zarf
brew link --formula zarf-dev/tap/zarf
"$(brew --prefix)/bin/zarf" version
```

Skip the uninstall if no cask is recorded. If the keg was removed, reinstall the
restored recipe with `brew install --formula zarf-dev/tap/zarf`. An unchanged
historical formula is also available as a fallback after resolving link ownership.
A tap revert alone does not convert installed casks back into formulas.
