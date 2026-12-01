# bidama-moji

moji (文字): strings — empty, present, longer

moji (文字): a blue bidama: strings — empty, present, longer

## Use

In a project's Bluefile:

```
source("bidama-moji", "github:pleme-io/bidama-moji", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("moji", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/moji/moji.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/moji` with its history.
