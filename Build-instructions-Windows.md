# Building on Windows

On Windows Ezra Bible App is built using a pre-built SWORD library from the repository [sword-build-win32](https://github.com/ezra-bible-app/sword-build-win32) to ease the build process. After having cloned the Ezra Bible App sources the build process can be simply invoked using the command `npm run build-win`.

## Setup and build

1. Install [git](https://git-scm.com/download/win).
2. Install [nodejs](https://nodejs.org). Important note: Ensure to install the *x86 version* (32-bit) of nodejs 14.x.
   Furthermore, when the setup assistant asks about *Tools for native modules*, make sure to tick the checkbox *Automatically install the necessary tools*. This will then install the windows build tools required to build the native addons of Ezra Bible App.

![Tools for native addons](https://raw.githubusercontent.com/ezra-bible-app/ezrabibleapp.net/master/assets/screenshots/nodejs_tools_for_native_addons.png)

3. Install Python 2 (needed by sqlite3 module) by running this command in an admin cmd shell (*Chocolatey* should be available based on the nodejs installation, otherwise you need to [install it first](https://chocolatey.org/install#individual)): `choco install python2`
4. Clone Ezra Bible App from the git repo or unpack the sources from a release.
5. Install dependencies and rebuild native extensions by running this command in the project dir: `npm run build-win`.

After performing these steps you can run Ezra Bible App by running this command in the project dir: `npm start`

### Create a release directory

To create a release directory that contains all necessary files, run the following command in the project dir: `npm run package-win`

After running the above command you will find a new directory `<project-dir>\release\ezra-bible-app-win32-ia32`.
The application binary within that directory is named `ezra-bible-app.exe`.

### Create an installer

To create an installer, run the following command in the project dir: `npm run installer-win`

After running the above command you will find a new installer binary in `<project-dir>\release\packages`.
The installer binary within that directory is named `ezra_bible_app-x.y.z-setup.exe`.
