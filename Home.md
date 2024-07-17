# Welcome to the DCSOlympus wiki!

<img src="https://github.com/Pax1601/DCSOlympus/assets/7738284/0744a6d3-ff01-4e3c-a2e2-8a92f45913fe" align="right" width="350" height="350"/>

### User guides
* [User guide](https://github.com/Pax1601/DCSOlympus/wiki/2.-User-Guide)
* [New user FAQs](https://github.com/Pax1601/DCSOlympus/wiki/3.-New-User-FAQs)

### Development guides
* [Frontend (client)](https://pax1601.github.io/DCSOlympus/client/index.html)
* [Backend (server)](https://pax1601.github.io/DCSOlympus/backend/html/index.html)

### Join in the discussion

<img align="left" width="30" src="https://github.com/Pax1601/DCSOlympus/assets/103559271/0ecff279-a87c-4e2d-a4c7-da98c74adf38" />

[**Join our Discord**](https://discord.gg/kNAQkhUHnQ)

# Installation guide

**If you have already installed v1.0.3, you must uninstall it first**, and then install 1.0.4, obviously if you’ve never installed Olympus before you can skip ahead a little bit. 


## Uninstalling Olympus v1.0.3

### Checking your units databases
If you didn't change anything in your units databases then don't worry there is nothing to do in this step, skip ahead to the next section.

If you did make changes to the Olympus database, like adding units or mods you’ll want to make a copy of these so you don’t lose them.

For most people they live in your `Saved Games\DCS.openbeta\Mods\Services\Olympus\client\public\databases` folder

If you went really crazy and fully added some new planes, weapons and weapons loadouts make copies of any files you changed as well before we uninstall everything.

### Removing v1.0.3
There were two ways you could have installed v1.0.3, depending on which way you installed Olympus determines how you need to uninstall it. Either:

A. You installed via an installer.
B. You manually unzipped the files into the correct locations.

#### Case A: Uninstalling 1.0.3 if you installed via an installer

You’ll need to remove it via Windows ‘installed apps’.

1. Open the Start Menu.
2. Click Settings, which looks like a cogwheel.
3. Click Apps.
4. Select Apps & features from the left-hand side menu.
5. Find the Olympus program in the list that appears.
6. Click the uninstall button that shows under the selected program or app.

If you didn’t see Olympus in your list and you were expecting to check very carefully before proceeding and/or consider if you maybe installed via the zip and forgot.

Once uninstalled go to [Removing the DCS Hooks and Scripts].

#### Case B Uninstalling 1.0.3 if you installed via a zip

Olympus needs to be removed from your DCS ‘Saved Games’ folder which most commonly is found in

`\Users\[user]\Saved Games\DCS.openbeta\Mods\Services\Olympus`

1. Remove this Olympus folder and its contents. 

**Note:** The folder name and location can vary, it will need to be correct for your system. If you installed to a custom folder location you’ll have to obviously go here instead.

2. Check your `\Users\[user]\Saved Games\` folder.
3. Remove any duplicate folders related to Olympus if they exist here.

Once uninstalled go to [Removing the DCS Hooks and Scripts]

**Note:** If you installed Olympus on multiple DCS instances you will obviously have to do this step for each instance. 

### Removing the DCS Hooks and Scripts
In case something went wrong during the uninstall process we need to remove the Olympus Hook. To do this navigate to:

`\Users\[user]\Saved Games\DCS.openbeta\Scripts\Hooks\`

You may have a file called ‘OlympusHook.lua’, delete this file and only this file.

Once done go to [Removing the net shell (netsh) rule]

### Removing the net shell (netsh) rule
People that setup Olympus to be accessible from other machines e.g. people using Olympus on a server, or PC acting like a server, will probably have setup a `netsh` rule. We’ve removed the requirement for this in v1.0.4 so we must tidy things up both to allow Olympus to work properly and for security.

The best way to check is to open up  ‘command prompt’ and enter:

`netsh http show urlacl`

You are going to see a lot of results, you are looking for things ‘Olympus related’ e.g. you may have a rule, or similar rules, that say:

`http://*:3001/olympus user=OlympusUser`

where **3001** may have a different value and **OlympusUser** will be your user.

If you see any you should remove them using the following command

`netsh http remove urlacl url="http://*:3001/olympus/"`

Obviously, take care and ensure you replace the relevant text with what it should say for your entry.

If you got this far you have successfully done the hard work and removed Olympus v1.0.3 from your system.


## Installing Olympus v1.0.4
**If you jumped ahead and you haven’t already uninstalled Olympus 1.0.3 ensure you go back and do this first, do not skip this step, otherwise... well you’ve been warned. **

There is also a video showing you this same information which is probably a lot easier to follow, [youtube link] though this guide has a little extra information within it for more niche setups.

### Downloading the manager.

Go to the github page and take a look at the [releases page](https://github.com/Pax1601/DCSOlympus/releases) and grab hold of the ‘manager’ version if you want to install Olympus on either your own machine or as a server. 

Ignore the archive version, that’s for a tiny, tiny, subset of people that automatically deploy Olympus who shouldn’t need instructions to know what to do with it, so there aren’t any.

### Extracting the thing.

**DO NOT extract the download into your DCS Saved games folder or your actual DCS install**, that isn’t where it should go.

Instead find another location for it on your computer, we recommend making a folder inside your Documents folder, but it can be extracted anywhere really.

Once you’ve done that take a look at the extracted files and locate the `install` script. Note, there is another filed called `installer` inside the Manager folders, ignore it.

### The install script

Run the script and follow the relevant prompts. Read, don't just click blindly. This downloads a few prerequisites automatically, such as Node as well as Olympus. **This might take some time**, especially on slow to moderate speed connections, or if you didn’t have the prerequisites already (don’t worry if you didn’t the script will get them for you, it just takes longer).

### Run the Olympus Manager

Before we get to the manager it is useful to understand now that Olympus is set up a bit like DCS is. There is a ‘core’ folder with the manager in it, which you just created, and Olympus’ instances which are a bit like the DCS Saved Games folder. 

You install and manage ‘instances’ with the Olympus Manager, though most people will just have one Olympus instance it’s still useful to know this should you want to make changes, like the passwords.

There are also some core important changes to how Olympus works now, so you shouldn’t need to ever run DCS as an admin for Olympus to work or do local firewall exceptions to use it on just your PC.

To install an ‘Olympus instance’, either run the shortcut on your desktop or find it and run it from within the relevant Olympus folder you made earlier.

Once that opens up you’ll see a bunch of useful things, like User and Troubleshooting guides. 

### Basic or Expert Mode

We call the default install mode basic mode but there is nothing basic about it, it just means it’s ‘easy’ to use, in fact it’s what we use to install Olympus ourselves. The eagle eyed will have noticed there is also an expert mode for those who need to fettle more, this isn’t a challenge or a fun hard game mode, it just doesn’t guide you through things logically and makes it easier to pick dumb settings if you want to do so, which can be useful for managing complicated setups.

So let's keep going with basic mode, you will want to click ‘Add Olympus’.

### Detecting DCS Saved Game Folders

The manager will detect where your DCS Saved Games folders are and give you the option to install to them, obviously you should pick the folder you want to install it to. Most people likely have just one folder and not be given a choice. If you do later try install again over this folder it’s like a factory reset of the install.

### Singleplayer Olympus or multiplayer

All this really means is do you want to only use and control Olympus from this computer, if you do pick Singleplayer. 

If you want others to be able to control your Olympus, from other computers, for example you are installing it on a server, pick Multiplayer. Remember you can always just reinstall again if you change your mind.

Pick the appropriate option you want to do.

### Set port and address settings.

We can now set these port settings for you, or if you want to pick different defaults you can do that instead. 

We recommend you pick ‘Auto apply settings’ and click Next. 

However, by choosing Manually set the next screen will give you options to pick manually a frontend or backend port. 

### Manually setting Olympus port and address settings.

**You will skip this step if you picked ‘Auto apply settings’ in the prior step.** 

If you instead manually pick, you’ll be prompted to pick ports for the front and backend port, the green tick indicates this port is probably free for use and not taken by another running process or Olympus instance. Note: you might have to click on the screen to see this update. 

However, if some things weren’t running at the time you might later find issues, not to worry if you have any problems just come back here and pick another that is free.

**Leave the option unchecked** for ‘Enable direct backend API connection’ it’s no longer needed for Olympus unless you are doing some real niche custom modding things, we’ll probably tell you in Discord if you should enable this otherwise leave it unchecked. 

### Pick some passwords

This step is so obvious I don’t think we are going to tell you how to do this. 

Remember to pick secure, long, passwords if you will be using this over the internet and not just on your PC. 

The passwords must also be different.

If you do have Olympus already installed, with chosen passwords, you can in future click next to keep the same passwords.

### Install the new camera control plugin.

We’ve got a new camera control plugin that lets you move the DCS camera around in missions to wherever you are looking within DCS, which is really neat. 

Obviously, we recommend you install this because it’s cool but here you get the option if you don’t want to. 

Importantly, **if you want to use the camera control functionality**, even with other people’s Olympus servers or machines, **you’ll need to install the plugin for yourself** by saying install here as it connects to your local DCS, this isn’t a server side thing.

Removing it is as simple as going through the Olympus manager again and instead of saying install it here, just say no and it will remove it. 

### Allow GitHub’s Electron

You might get a prompt to Allow Electron to run, but not everyone will, it’s something we use to build Olympus made by GitHub, you can have a read about it on the internet if you want.

If you do see the prompt click ‘Allow’ and you’ll finish your Olympus install.

### Enjoy Olympus

Okay hopefully that worked for you and you can launch Olympus, follow the instructions on screen. You don’t need the manager open to run Olympus with DCS.

Remember to load up a mission and remember to unpause the game or server or Olympus can’t do anything.

If you do have any problems, or want to change any settings, you can ‘Return to the main window’ and instead click ‘Change settings. This is also how you find the super important logs you must share with us if you want help from people in discord. Also see [troubleshooting]

### Change Settings / Uninstall Olympus

Once you’ve installed an Olympus instance you’ll see it listed here, clicking ‘Edit Settings’ will walk you back through the wizard again to amend the relevant settings. You can also see ‘Open logs’ that will open the two logs people need to help troubleshoot issues. 

You can also uninstall that specific Olympus instance as well, note this doesn’t remove every instance of Olympus from your machine just that specific one so if you want to remove them all you’ll have to repeat this process. 