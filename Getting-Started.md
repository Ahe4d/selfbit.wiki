# Selfbit
A Discord selfbot written in Node.js.


## Running
First, grab [Node.js](http://nodejs.org). Then, run the Command Prompt (Windows) or Terminal (Mac/Linux), or even [Termux](https://play.google.com/store/apps/details?id=com.termux) (Android). Then, you'll want to `cd` into the directory where you placed Selfbit. When you have done that, run `npm install`. Let it finish installing, then open Discord.


In Discord, open User Settings, Appearance, and toggle on Developer Mode. In your file browser, open the Selfbit folder, and open `auth.json (example)` in a text editor (Most preferrably [Atom](http://atom.io)). Go back to Discord, right click your avatar, click Copy ID, go back to your text editor, and replace client id with what you copied.


Go back to Discord, and hit CTRL+SHIFT+I (Windows) or CMD+OPT+I (Mac), which will open up the Developer Tools. Click Application, the Discord URL, and click Local Storage. Scroll down until you find token, copy it's string, go back to the text editor, and replace client token with what you copied. **IMPORTANT: DON'T GIVE YOUR TOKEN OUT TO ANYONE. SOMEONE COULD ACCESS YOUR ACCOUNT WITH THE DISCORD API IF THEY HAVE YOUR TOKEN** 


After you have supplied the client ID and token, save the file as `auth.json`. Go back to the Command Prompt/Terminal/Termux, and run `node selfbit.js`. If the selfbot successfully logged in, a message in the command prompt will say "Logged in as username#discriminator!"