Welcome to the ttj-asset-desktop-client wiki!

## Basic Framework

We're using the following framework.

- [SimulatedGREG/electron-vue](https://github.com/SimulatedGREG/electron-vue) for application.
- [Vue.js 2 Material Component Framework | Vuetify.js](https://vuetifyjs.com/) for global design.
  - [documentation](https://vuetifyjs.com/vuetify/quick-start)
  - [github](https://github.com/vuetifyjs/vuetify)

## How to release

1. Make a new draft release in github > code > release (fix version code vN.N.N)
2. On master branch merge, via Travis CI and Appveyor artifacts are automatically built and uploaded to the draft release
please check that version code in `package.json` matches the github release version.
3. Publish draft release in github > code > release

