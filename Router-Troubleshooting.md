<h2 align="center">Objective: To help you use a router for robotics.</h>

***
### Contents
- [Prerequisites](#prerequisites)
- [Router Settings](#router-settings)
  - [Getting There](#getting-there)

# Prerequisites
You will need
- The VM we set up in [[Software Setup]]
  - Technically, this is not a strict requirement, but I'll assume you have it set up. If you don't, you should at least know how to use your OS's terminal
- Proximity to our WAP (aka router)

> Note: our router (as of 2023) is a NETGEAR R6020 router. This is labeled on the router itself, but in case that label is damaged, here you go.

> Note: the login credentials to the router are also labeled on the router itself. I will not include them on this public document.

# Router Settings
The router settings page gives you access to a variety of tools. Some of the most useful include easily viewing all other connected devices (and their IP addresses) and assigning a static IP address.

## Getting There
To actually get to the settings page,
- Connect to the router
  - The router should be powered via its barrel jack connector. It needs nothing more, though it may have other things connected to it
  - After several seconds (30 or so), it should show up in your list of connections just like a normal WiFi network
- Go to the settings page
  - First try `192.168.1.1` in the address bar of your web browser.
  - Next, try `routerlogin.net`
  - Then, try `routerlogin.com`
  - Failing those, assuming a Windows device, open [Windows Powershell](https://learn.microsoft.com/en-us/powershell/scripting/learn/ps101/01-getting-started?view=powershell-7.4#where-do-i-find-powershell). Otherwise, open your terminal if you are running [Mac](https://www.howtogeek.com/682770/how-to-open-the-terminal-on-a-mac/#how-to-open-terminal-using-spotlight-search) or [Linux](https://letmegooglethat.com/?q=how+to+uninstall+Linux).
    - On Windows, run `ipconfig`. Find the router's address like [this](https://drive.google.com/file/d/1LyExTUOJ0AKgUlVq4wNBlj1c6QmmSmjC/view?usp=drive_link). Now try the address listed as `Default Gateway`.
    - Otherwise, run `ifconfig`. Find the router's address like [this](https://drive.google.com/file/d/1tS16-bUvMRItnpMWheF4a6QIw6-xCqSS/view?usp=drive_link).
- Type in the credentials. I choose not to reproduce the credentials here, publicly, since they are on the router itself.
