Content coming soon.  This is planning/placeholder text.

# How to develop for Olympus

## Pre-requisites
1. Basic Git
1. Basic Node
1. VS Studio
1. Google Chrome
1. Typescript, HTML and CSS

## The steps
1. Install DCS Olympus via executable
1. Fork Olympus
1. Clone your fork to a location where you will work on the code (outside of DCS folders)
1. Open **~/client/** folder in VS Code (ctrl+k, ctrl+o; select folder)
1. Verify you have "package.json" in the _root folder_ within VS Code, if not present, you have opened the wrong directory (~/client/ needs to be your root folder.)
1. Open a new terminal to ~/client/ (ctrl+shift+')
1. Type: npm install
1. Start a DCS mission (local or multiplayer)
1. In VS Code, in the Run menu, choose Start Debugging (or press F5), wait for Chrome to load
1. If you get an alert from within VS Code, choose "Debug anyway"
1. Log in using credentials as set when using the configurator
1. If you are getting "incorrect password" message, copy and paste [DCS Openbeta]/Mods/Services/Olympus/olympus.json into your forked code in the root folder (this should overwrite the pre-existing file.)