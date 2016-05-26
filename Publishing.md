## Publishing Process

1. Build the library `npm run build`
2. Bump the version number `npm version [patch|minor|major]`
3. Push the latest bump `git push && git push --tags`
4. Remove "config", "scripts", "browserify", "babel", "eslintConfig", & "devDependencies" from **package.json**
5. Publish the module `npm publish`
6. Publish the documentation `npm run deploy`
7. [Create a release on Github](https://github.com/pixijs/pixi-gl-core/releases/new)