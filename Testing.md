We use [Jest](https://facebook.github.io/jest/docs/en/tutorial-react.html) for unit testing, and [Cypress](https://cypress.io) for integration testing. Integration test files live under `./cypress/integration`, and the unit test files live along side the implementations in `./src/`.

## Testing Setup

[Watchman](https://facebook.github.io/watchman/docs/install.html) - used for Jest and file watching

```sh
# macOS
brew install --HEAD watchman
```
## Integration Testing

***NOTE:*** the app must be running as well

```sh
yarn run cypress:open # gui test runner
yarn run cypress:run # cli test runner
```

## Unit Testing

```sh
yarn test
yarn test -- path/to/test.js # runs a single test file
yarn test:watch # Runs Jest in file watch mode
yarn test:coverage # Runs Jest test coverage metrics
```

## Editor Integrations

#### For the (neo)vim fam

If you use [vim-test](https://github.com/janko-m/vim-test), have a look at the included `.vimrc`. It provides an easy way to run integration or unit tests. You'll need to have your `~/.vimrc` or `~/.config/nvim/init.vim` setup to support per project `.vimrc` settings.

To do that, simply add the following to your (neo)vim config:

```viml
set exrc
set secure
```
