## Installing
This project has a kind of screwy git history, and the branch `master` is abandoned. Make sure you're in the `develop` branch or nothing will work.

## Running locally
`node index.js`

If you have the Heroku command-line-interface set up, you can also use `heroku local`

## Building a new version of the packaged apps
If you're modifying the code for the player, you'll probs want to run `npm install` on `/player`. It could take more than one computer to generate the packaged apps, so instead, I recommend that you get your changes working in `/player` and then manually copy them over into each app package in `/electron-cache`.

`node package.js` should generate new versions of the apps. If that doesn't work, figure out how to run package.js

### macOS Issue
Initially, the macOS package won't work. You'll want to resolve all symbolic links in `/electron-cache/photron-darwin-x64/photron.app/Contents/Frameworks`. This means replacing `/Electron Framework.framework/Electron Framework` with `/Electron Framework.framework/versions/A/Electron Framework`, and so on with the other files in that directory, and the other frameworks. I do this in 2 commits to make sure git doesn't confuse files with the same names:

1. Delete the aliases
2. Move the files