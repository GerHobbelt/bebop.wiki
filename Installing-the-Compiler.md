# Shell (Unix)

```sh
bash -c "$(curl https://bebop.sh)"
```

# npm Package
You can install the Bebop compiler from npm, either globally to make bebopc available on your PATH, or locally to a node package for use in npm scripts.

Globally

```sh
# yarn
yarn global add bebop-tools
# npm
npm install -g bebop-tools

bebopc --version
```

Locally
```sh
# yarn
yarn add --dev bebop-tools
# npm
npm install --save-dev bebop-tools
```

# Manual Installation

## Windows

1. Download the latest [release](https://github.com/RainwayApp/bebop/releases).
2. Unzip it somewhere.
3. Add the directory containing the executable to your system PATH: Control Panel > System > Advanced System Settings > Environment Variables... > Path

Now you can invoke `bebopc` from anywhere in Powershell or CMD.