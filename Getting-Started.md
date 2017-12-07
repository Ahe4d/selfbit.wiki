**NOTE:** This document assumes you are running the [2.0.0-dev version](../tree/2.0.0-dev) of selfbit. The older document for the [1.0.0-legacy version](../tree/1.0.0-legacy) can be found [here](./Getting-Started-(legacy)).
***
### REQUIREMENTS
* [Node.js](https://nodejs.org)
* a text editor like [Notepad++ (if you're on Windows)](https://notepad-plus-plus.org) or [Atom](http://atom.io)
***

### INSTRUCTIONS
1. Head to the [Node.js](https://nodejs.org) homepage and download & install the latest version.
2. Extract the selfbit folder anywhere, like your desktop. Open a command prompt or terminal and `cd` to the selfbit folder.
3. In the file explorer, open the `config` folder and open `config.json (example)` in your text editor. 
4. Edit the file to use your account token (you can grab this from a computer running the Discord client) and the selfbot prefix. *(Follow the guide [here](./Configuration) on how to setup the `config.json`)* After you are finished making changes, save the file as `config.json`.
5. In the command prompt, run `npm install` so the required dependencies to run selfbit are installed.

When finished with all these steps, run either `run.bat` (Windows) or `run.sh` (Mac/Linux). If all goes well, your command prompt should look like this:

![successful run](https://i.imgur.com/B0kyKAh.png)