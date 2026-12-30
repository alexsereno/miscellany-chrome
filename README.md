# Miscellany Chrome Extension

Save articles, highlight text, and sync your reading list with [Miscellany](https://miscellany.asereno.com).

## Install in Chrome

1. Download the latest release ZIP: [**miscellany-chrome.zip**](https://github.com/alexsereno/miscellany-chrome/releases/latest/download/miscellany-chrome.zip)
2. Unzip `miscellany-chrome.zip` somewhere you won't delete it (for example, `~/Documents/miscellany-chrome`).
3. Open `chrome://extensions` in Chrome.
4. Turn on **Developer mode** using the toggle in the top-right corner.
5. Click **Load unpacked** and select the unzipped folder (the folder containing `manifest.json`).
6. Pin the Miscellany icon to your Chrome toolbar.

### Sign in

Click the Miscellany toolbar icon on any article:
- If you're already signed in on [miscellany.asereno.com](https://miscellany.asereno.com), the extension connects automatically.
- Otherwise, a Miscellany sign-in tab opens so you can sign in to both the website and the extension at once.

## Updating

1. Download the latest [**miscellany-chrome.zip**](https://github.com/alexsereno/miscellany-chrome/releases/latest/download/miscellany-chrome.zip) and replace the files in your unpacked folder.
2. Open `chrome://extensions` and click the **Reload** icon on **Miscellany Clipper**.

*(Alternatively, if you use Git, you can `git clone https://github.com/alexsereno/miscellany-chrome.git`, load the `extension/` folder unpacked, and run `git pull` + reload in `chrome://extensions` whenever there's an update.)*
