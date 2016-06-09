### I've installed ScriptSafe and now every site I visit is broken. Why?

ScriptSafe by default adopts a "block first, ask later" approach. In other words, you need to give permission to sites to load by either adding them to your whitelist or allowing them for the session.

### How do I use ScriptSafe?

Browse the Internet as you normally would. If a site does not work, you will need to allow it. Click on the ScriptSafe icon in the toolbar and you'll see what was blocked and various buttons for each.

You might find the [**Getting Started**](./Quick-Start) page helpful.

### Allow? Trust? Deny? Distrust? What are these?

* **Allow** = allow the current domain (e.g. docs.google.com)
* **Trust** = allow the entire domain (e.g. www.google.com, docs.google.com, etc.)
* **Deny** and **Distrust** are the same as above, except they block.

### What is "Temp."?

The **Temp.** button allows you to temporarily allow/block a domain for **the current browsing session**. These allowances/blockages will be forgotten when you exit your browser.

### I don't want every site I visit to be blocked.

Enable the **Respect Same-Domain** option. If you do this, I recommend you also enable the **Paranoia Mode** option for added security.

### I don't want domains I've allowed to load on a page I don't have whitelisted.

Enable the **Paranoia Mode** option.

### How do I hide the "Rating" button in the panel?

Disable the **Show Rating Button** option.

### I don't want unwanted content providers to load even if I whitelist them

Set **Unwanted Content Mode** to **"Strict"**.

### I don't want to see social widgets/feed/etc.

Enable the **Antisocial Mode** option.

### How do I install the latest version?

You'll always be able to see what the latest version is here: https://github.com/andryou/scriptsafe/releases

Note: Legacy releases *do not have WebRTC Protection* and *do not match the version on the Web Store*. The official release is marked with a green **Latest Release** label.

You have the option of:

1. Waiting for the latest version to be published on the [Chrome Web Store](https://chrome.google.com/webstore/detail/scriptsafe/oiigbmnaadbkfbmpbfijlflahbdbdgdf) and automatically pushed to your machine
2. Manually installing to the latest version

If #2, please follow the below steps:

1. Go to https://github.com/andryou/scriptsafe/releases and download the latest stable release (**the non-legacy one** if you want WebRTC Protection incorporated). If you want to help beta test or feel adventurous, you can download a ZIP of the latest and greatest code here: https://github.com/andryou/scriptsafe (click on **Clone or download** then **Download ZIP**)
2. Extract the ZIP file to its own folder anywhere on your computer
3. Copy and paste **chrome://extensions** into your browser address bar and press Enter
  * Make sure you have either removed or disabled the Chrome Web Store version of ScriptSafe (ID: oiigbmnaadbkfbmpbfijlflahbdbdgdf)
4. Enable "**Developer Mode**
5. Click on **Load unpacked extension**, navigate to the folder you extracted ScriptSafe to in step #2 and click on OK
6. (optional) Scroll down to ScriptSafe and enable "**Allow in incognito**"

To update your local instance at any time, repeat the steps again but skip #4 and #6.