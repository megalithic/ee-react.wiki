## OS Dependencies

#### macOS

```sh
brew install node
brew install yarn
```

#### Debian/Ubuntu

Install `node`

```sh
curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
sudo apt-get install -y nodejs
```

Install `yarn`

```sh
curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
sudo apt-get update && sudo apt-get install yarn
```

## Project Dependencies

```sh
nvm use # assuming you are using `nvm` for version managing, otherwise, make sure you are using `node-8.x`
yarn # or `npm install` if you don't have `yarn` installed
```