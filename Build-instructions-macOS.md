# Building on macOS

The following instructions have been verified on macOS _Big Sur_. The assumption is that commands are run in the _Terminal_ application.

## Install dependencies

1. Install XCode from the App Store.
2. Install Command Line Developer Tools (contains Compiler toolchain, git, etc.) by running this command: `xcode-select --install`.
3. Install the homebrew package manager by running this command: `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`.
4. Install some packages with homebrew by running this command: `brew install pkg-config cmake subversion npm nvm icu4c`.
5. Install the macOS specific npm package electron-installer-dmg by running this command: `npm install -g electron-installer-dmg`.

## Setup and build

1. Ensure that you have a compatible nodejs version (18.x). You should be able to switch node versions using the nvm command (see [this blog post](https://michael-kuehnel.de/node.js/2015/09/08/using-vm-to-switch-node-versions.html)).
2. Clone Ezra Bible App from git repo or unpack sources from release.
3. Install Ezra Bible App dependencies by running this command in the project directory: `npm install`.
4. Rebuild C/C++ dependencies by running this command in the project directory: `npm run rebuild`.

After performing these steps you can run Ezra Bible App by running this command in the project directory: `npm start`.

## Creating a release directory

To create a release directory that contains all necessary files, run the following commands in the project directory:

```sh
npm run purge-build-artifacts
npm run package-mac
```

After the process is completed you will find a new directory `<project-dir>/release/Ezra Bible App-darwin-x64/`.
In that directory you find an application package named `Ezra Bible App.app`.

## Signing and notarizing the app

Prerequisite: Apple Developer account.

Before you can sign and notarize Ezra Bible App on macOS you need to have the code signing certificates from your Apple developer account available on your Mac.

To sign Ezra Bible App run the following command in the project directory:

`npm run sign-mac`

Signing the app will take a minute or two.

To notarize Ezra Bible App run the following command in the project directory:

`npm run notarize-mac`

You will be asked for your Apple ID, the corresponding password and your Team ID (get the Team ID from your [Apple Developer account page](https://developer.apple.com/account)). This is a lengthy process (may take 20-25 minutes). Once notarization is done you will see the following message:

`App was notarized successfully!`

## Creating a DMG image for distribution

Once you have signed and notarized the app you can create a DMG image for distribution by running the following command in the project directory:

`npm run dmg-mac`

After the process is completed you will find a new DMG file at `<project-dir>/release/Ezra Bible App.dmg`.
