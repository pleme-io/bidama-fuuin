# bidama-fuuin

fuuin (封印): seal — k-of-n threshold signing

fuuin (封印): a blue bidama: seal — k-of-n threshold signing

## Use

In a project's Bluefile:

```
source("bidama-fuuin", "github:pleme-io/bidama-fuuin", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("fuuin", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/fuuin/fuuin.b
```

`nix flake update blue` takes a new blue.

## Regenerate

The locks and the catalogue are generated, never edited:

```
blue lock . bidamas/*/
nix flake lock
nix run .#regen
```

Every other file but `bidamas/` and `heni/` is rendered by repo-forge from this repository's `(defrepo bidama-fuuin ...)` row in pleme-io/repo-forge `repos.lisp`; `repo-forge check --catalog repos.lisp --only bidama-fuuin` says where it drifted.

## History

Split from pleme-io/blue's `bidamas/fuuin` with its history.
