If you are having technical issues getting Olympus to work, follow this troubleshooting guide as it will help fix most common issues.

## Do not skip any steps!

It is important to ensure you've followed all the steps below before asking for help.

99% of the time, your issue will be solved by one of the following. If you are still having issues after reading this guide, please post a detailed description (description, log files, screenshots etc) of your issue in the _Community Support_ section of our [Discord](https://discord.gg/Gxqv97FZz8).

## The basics

### "This looks kind of broken!"

If your web browser looks like this:

![image](https://github.com/Pax1601/DCSOlympus/assets/66554898/05c043cd-64ca-4a18-9fc5-85c7090b6031)

Then you have an extension which is affecting your web pages.  You need to either:

    a. Use incognito mode; OR
    b. Disable extensions

Additionally, some password managers or other apps may present an alert bar across the top of the page which may also cause this issue. Dismiss or close the alert to see if that resolves the problem.

### Have you tried turning it off and on again?

Yes, yes, but the meme has plenty of truth. Try restarting your server, DCS or computer.

### Are you running the right version?

![Shortcuts](https://github.com/Pax1601/DCSOlympus/assets/66554898/aaf4c1ba-1766-49c7-9094-9c5e630de134)

* Run the client version for standalone/local
* Run the server version for dedicated servers

### Do you get a debug notice at the start of a mission?

Is the DCS part working?  When starting a mission you should see a debug notice similar to this:

![image](https://github.com/Pax1601/DCSOlympus/assets/66554898/5dfbae8b-3fa3-45b4-8452-6657ee52f31f)

### Check the log files

There are two key places to get information. Examining these may give you a clue as to what might be the issue.

1. Your Olympus log file
2. Your DCS log file

Which are both located in `<DCS Saved Games folder>\Logs`

## Installation

## Protocols, Firewalls and Ports

> Note that whenever changing ports in olympus.json directly or via the configurator then you _must_ restart DCS and the Olympus server if they're running.

### Are you running under HTTP or HTTPS?

Unless you have an SSL certificate, you will not be running under HTTPS.  Ensure you are running under HTTP by manually typing in the whole address (e.g. http://localhost:3000.)  Some browsers default to HTTPS and so need to be told to use HTTP.

### Are the necessary ports open on your server's firewall?

A firewall rule may be required for inbound TCP ports 3000 (or whatever port you've chosen to use). These rules should be general port rules, not application rules. **Note that unlinke older versions of Olympus, from v1.0.4 onward only the frontend port must be forwarded**.

### Are the ports available?

Sometimes, other applications are already using the ports and so Olympus cannot use them, and so you need to find one which is not in use. For example, try changing the backend port to a different value using the Manager.

### Are the ports you configured open?

From a command line run the following command line when you believe Olympus is running and see if the ports are open:

    netstat -an | findstr 3000

### Port forwarding

You may need to setup Port Forwarding for port 3000 (or whichever you are using).

1. Open "Windows Defender Firewall"\
![image](https://github.com/Pax1601/DCSOlympus/assets/55553527/a32bf88c-e5e2-4636-b790-47116481c87d)

2. Navigate to "Advanced settings"\
![image](https://github.com/Pax1601/DCSOlympus/assets/55553527/e0bd0171-4742-48d9-b251-0f495e9e71fc)

3. Go into "Inbound Rules" and create a "New Rule...".
Select "Port"\
![image](https://github.com/Pax1601/DCSOlympus/assets/55553527/3915e7ae-93bc-49f7-8b15-4e843a399d47)

4. Select "TCP" and specify the port that will be used for Olympus.\
![image](https://github.com/Pax1601/DCSOlympus/assets/55553527/f08a8f36-e062-45fa-814d-e7de2a969ff6)

5. Select "Allow the connection".\
![image](https://github.com/Pax1601/DCSOlympus/assets/55553527/d50f3758-5853-4501-86cb-41f8ca417fcc)

6. Select all the options for "Domain", "Private" and "Public".\
![image](https://github.com/Pax1601/DCSOlympus/assets/55553527/cf7e3c65-560d-459b-a8b2-f23462f030d9)

7. Give it a name and click "Finish".

Now you've added the rules for the ports.

## Other applications

### Do you have Adobe Creative Cloud?

Adobe CC uses Node, which can cause issues with a newer installation of Node. You may be able to run Olympus and Adobe by removing one version of Node.  We're yet to get to a full solution on this one, so please stay tuned. 

## I need more help!

If all failed, ask for help in the Community Support channel of our [Discord](https://discord.gg/Gxqv97FZz8). To help us understand what might be the issue, be ready with:

1. A detailed description of your issue 
2. Your Olympus log file - `<DCS Saved Games folder>\Logs\Olympus_log.txt`
3. Your DCS log file - `<DCS Saved Games folder>\Logs\dcs.log`
4. Screenshots of the issue if it is useful.

> Without these we will struggle to help you.  (It also shows you have read this document and tried as much as you could.)
***
