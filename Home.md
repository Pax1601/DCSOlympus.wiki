# Welcome to the DCSOlympus wiki!

<img src="https://github.com/Pax1601/DCSOlympus/assets/7738284/0744a6d3-ff01-4e3c-a2e2-8a92f45913fe" align="right" width="400" height="400"/>

## User guides
* [User guide](https://github.com/Pax1601/DCSOlympus/wiki/4.-Developer-Guide)
* [New user FAQs](https://github.com/Pax1601/DCSOlympus/wiki/3.-New-User-FAQs)

## Development guides
* [Frontend (client)](https://pax1601.github.io/DCSOlympus/client/index.html)
* [Backend (server)](https://pax1601.github.io/DCSOlympus/backend/html/index.html)

## Join in the discussion

<img align="left" width="30" src="https://github.com/Pax1601/DCSOlympus/assets/103559271/0ecff279-a87c-4e2d-a4c7-da98c74adf38">

[**Join our Discord**](https://discord.gg/kNAQkhUHnQ)

# Quick installation guide
## For local installations (Single player or non-dedicated servers)
1. Download the latest release archive from the [Github releases page](https://github.com/Pax1601/DCSOlympus/releases)
2. Unpack the archive
3. Install node.js with the provided installer (node-v20.10.0-x64.msi). You can change where node.js is installed if you wish to do so, but keep the other options to their default values
4. Run the Olympus installer and select the Local installation option
5. Configure the options via the installer. You can keep the default frontend and backend ports, but you will have to enter new Game Master, Blue Commander, and Red Commander passwords
6. Start a mission, click on the Olympus Client shortcut on your desktop, and enjoy! 

## For Dedicated server installations
1. Download the latest release archive from the [Github releases page](https://github.com/Pax1601/DCSOlympus/releases)
2. Unpack the archive
3. Install node.js with the provided installer (node-v20.10.0-x64.msi). You can change where node.js is installed if you wish to do so, but keep the other options to their default values
4. Run the Olympus installer and select the Dedicated server installation option
5. Configure the options via the installer. You can keep the default frontend and backend ports, but you will have to enter new Game Master, Blue Commander, and Red Commander passwords
6. Enable port forwarding for TCP & UDP on the frontend and backend port you selected during the step above
7. For security reasons, your Olympus server will not be reachable from outside computers by default. To achieve that you have two options. <br>
    a) Run your DCS Server (not the Olympus server!) as administrator <br>
    b) Enable url reservation for your user. To do so, run this command on a administrator command window: <br>
    `netsh http add urlacl url="http://*:<backend port>/olympus/" user=<user-running-olympus>` <br>
    Replace `<backend port>` with the backend port you selected during installation (3001 by default) and `<user-running-dcs>` with the name of the user that executes the DCS server. Note that this step is only required once, but must be repeated if the backend port is modified.
8. Start the Olympus server running the shortcut on your desktop
9. Start a mission and enjoy! People will be able to connect to your Olympus using their browsers by entering `<server address>:<frontend port>` in the address bar of any up-to-date browser.

## Common installation problems
If you are not able to connect to Olympus, check these first:
### For both installation types
1. **Olympus was installed in the correct directory**: we can't detect the correct location of the Saved Games folder of your DCS installation, so the default value may be wrong if you manually changed the name of the directory. Rerun the installer and point at the correct folder;
2. **DCS is running, a mission is active and is not paused**
### For Local installations only
3. **You selected the correct installation type**: Olympus won't work if you selected "Dedicated server installation" but didn't perform steps 6 to 9 of the "Dedicated server installation" guide.
### For Dedicated server installations only
4. **You run DCS Server as admin or executed the netsh command**
5. **You opened the client and backend ports in your firewall**
6. **Olympus server is running**
7. **The selected ports are free**

If all failed, ask for help in the Community Support channel of the Discord, or create an issue here on Github. To receive support, attach your `Olympus_log.txt` and `dcs.log` files. The first is located in `<user home folder>\AppData\Local\Temp`, while the second is in `<DCS Saved Games folder>\Logs`. **Help requests without these files will be ignored!**.
