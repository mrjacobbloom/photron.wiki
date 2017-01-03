Welcome to the photron wiki!

## Building a new version of the packaged apps
If you're modifying the code for the player, you'll probs want to run `npm install` on /player

I haven't tested this, but `npm package` should generate new versions of the apps. If that doesn't work, figure out how to run package.js

You'll want to resolve all symbolic links in `/electron-cache/photron-darwin-x64/photron.app/Contents/Frameworks`. This means replacing `/Electron Framework.framework/Electron Framework` with `/Electron Framework.framework/versions/A/Electron Framework`. I do this in 2 commits to make sure git doesn't confuse files with the same names:

1. Delete the aliases
2. Move the files