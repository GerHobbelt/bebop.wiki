# Shell (Unix)

```sh
bash -c "$(curl https://bebop.sh)"
```

# PowerShell (Windows)
```sh
 irm https://bebop.sh | iex
```

# npm Package
You can install the Bebop compiler from npm; we do not recommend installing it globally, instead do so locally to a node package for use in npm scripts.

Globally

```sh
# yarn
yarn add bebop-tools -D
# npm
npm install bebop-tools --savedev
```