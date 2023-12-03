# How to develop for Olympus

## Basic setup

### Pre-requisites
1. Basic Git
1. Basic Node
1. VS Studio
1. Google Chrome
1. Typescript, HTML and CSS

### The steps
1. Install DCS Olympus via executable
1. Fork Olympus
1. Clone your fork to a location where you will work on the code (outside of DCS folders)
1. Open **~/client/** folder in VS Code (ctrl+k, ctrl+o; select folder)
1. Verify you have "package.json" in the _root folder_ within VS Code, if not present, you have opened the wrong directory (~/client/ needs to be your root folder.)
1. Open a new terminal to ~/client/ (ctrl+shift+')
1. Type: ```npm install```
1. Start a DCS mission (local or multiplayer)
1. In VS Code, in the Run menu, choose Start Debugging (or press F5), wait for Chrome to load
1. If you get an alert from within VS Code, choose "Debug anyway"
1. Log in using credentials as set when using the configurator
1. If you are getting an "incorrect password" message, copy and paste [DCS Openbeta]/Mods/Services/Olympus/olympus.json into your forked code in the root folder (this should overwrite the pre-existing file.)

## Plugins

### How plugins work with Olympus

Plugins created outside of the Olympus team are designed to be comiled and injected into the ```~/client/public/plugins``` folder, where Olympus will scan when the browser is loaded.  This means two key things:

1. Your plugin can be stored in its own Git repo
2. To uninstall a plugin, you only need to delete the plugin's directory

![image](https://github.com/Pax1601/DCSOlympus/assets/66554898/49a06f13-84f7-46f9-a35c-6be2ce1dd884)

### Creating a plugin

A boilerplate plugin is available so that you can get started easily.  These instructions assume this directory structure.  If you use anything else then you will need to make adjustments to the paths in the plugin's files.

1. Copy ~/client/plugins/_boilerplate directory
2. Paste the directory AS A SIBLING of your DCS Olympus code:
   1. 📁 DCSOlympus
   2. 📁 _boilerplate
3. Rename the copied plugin directory as desired
4. Open your plugin folder in VS Code
5. Change the files' contents as follows:
   1. ~/copy.bat: open the file, change directories to the required name which will be used when copied to Olympus
   2. ~/package.json
      1. name
      2. version
   3. ~/plugin.json: all values as required
   4. ~/src/boilerplate.ts
      1. filename
      2. exported class name
      3. returned string from ```getName()``` method
   5. ~/src/index.ts
      1. ```import``` statement
      2. returned ```new``` object declaration
6. In a terminal:
   1. type: ```npm install```
   2. type: ```npm run build```
7. Verify plugin has been transpiled into ~/../DCSOlympus/client/public/plugins
8. Run Olympus in the browser, check console to see that the confirmation messages appear

## Custom events

### Events you can listen for

* unitdeselection - when units are deselected
* unitselection - when units are selected
* _Many more TBC_