# 🍺 Malt

A [Homebrew](https://brew.sh/) tap for [naiveproxy](https://github.com/klzgrad/naiveproxy) (macOS & Linux).

## Usage

```sh
brew tap jevejoze/malt
brew install naiveproxy
# Or just
brew install jevejoze/malt/naiveproxy
```

### Configuration & Service

Edit the configuration file at:

```sh
$(brew --prefix)/etc/naiveproxy/config.json
```

Start or restart the background service:

```sh
brew services start naiveproxy
brew services restart naiveproxy
```

## Formulae

- [naiveproxy](https://github.com/klzgrad/naiveproxy)
