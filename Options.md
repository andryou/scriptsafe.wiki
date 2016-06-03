## General Settings

* **Enable** - control whether nor not ScriptSafe is enabled or disabled *(default: enabled)*
* **Enable Syncing** - control whether or not your settings/lists are synced across your devices *(default: disabled)*
  * **Sync Settings FROM Google Account** - force a download of ScriptSafe settings
  * **Sync Settings TO Google Account** - force syncing of your settings to your other devices
* **Default Mode** - if a domain is neither whitelisted/blacklisted, this setting will tell ScriptSafe how to handle it *(default: Block)*
* **Disable and Remove** - &lt;SCRIPT&gt;, &lt;OBJECT&gt;, &lt;EMBED&gt;, &lt;IFRAME&gt;, &lt;FRAME&gt;, &lt;APPLET&gt;, &lt;AUDIO&gt;, &lt;VIDEO&gt;, &lt;NOSCRIPT&gt;, &lt;IMG&gt;
* **XML HTTP Request Handling**	- **(advanced users)** control which XML requests are listed in the panel for whitelisting/blacklisting *(default: Control Cross-Domain Requests (allow Same-Domain))*
  * Options:
    * **Disable**
	* **Control Cross-Domain Requests (allow Same-Domain)**
	* **Control All Requests**
* **Show Sync Notification** - control if a notification is shown when settings synced **to** your Google Account *(default: enabled)*
* **Show Import Sync Notification** - control if a notification is shown when settings synced **from** your Google Account *(default: enabled)*
* **Show Update Notification** - control if an update notification is shown when an update for ScriptSafe is available *(default: enabled)*
* **Show Changelog on Update** - control if an update changelog is opened when ScriptSafe is updated *(default: enabled)*

## Privacy Settings

* **Block Unwanted Content** - if enabled, domains are checked against a list of ad / malware domains and blocked; domains gathered from MVPS HOSTS, hpHOSTS (ad / tracking servers), Peter Lowe's HOSTS Project, MalwareDomainList.com *(default: enabled)*
* **Block Unwanted Cookies** - wipe out cookies from unwanted content providers (referred to above) *(default: enabled)*
* **Unwanted Content Mode** - control how strict you want unwanted content blocking to be *(default: Relaxed)*
  * Options:
    * **Relaxed** - whitelisted domains in the unwanted domain list will not be blocked
	* **Strict** - domains in the unwanted domain list will be blocked even if whitelisted
* **Antisocial Mode** - remove/block social widgets and plugins, even if whitelisted *(default: disabled)*
* **WebRTC Protection** - prevent IP address leakage *(default: Protect Local IP)*
  * Options:
    * **Disabled**
	* **Protect Local IP**
	* **Protect Local and Public IPs**
* **Remove Webbugs** - remove "invisible" third-party elements *(default: enabled)*
* **Block Click-Through Referrer** - blocks referrer information when clicking on external links *(default: enabled)*
* **User-Agent Spoof** - spoofs your user-agent (browser and OS) *(default: Off)*
* **Referrer Spoof** - spoofs where you came from *(default: Off)*
  * Options:
    * **Off**
	* **Same Document** - if visiting http://www.example.com/page.html =&gt; referrer will be http://www.example.com/page.html
	* **Same Domain** - if visiting http://www.example.com/page.html =&gt; referrer will be http://www.example.com/
	* **Custom** - set a custom value to be the referrer for all page visits

## Behavior Settings

* **Page Link Opening Behaviour** - modifies how all links are opened *(default: -Unchanged-)*
* **Respect Same-Domain** - allow same-domain elements to load *(default: disabled)*
* **Auto-Refresh Page** - auto-refresh page after list change *(default: enabled)*
* **Show Rating Button** - adds rating button under domains in tab popup *(default: enabled)*
* **Classic Options Mode** - if enabled, the ScriptSafe panel closes everytime an option is clicked *(default: disabled)*
* **Sort by Domain** - sorts URL lists throughout ScriptSafe (in the Options page and in the Panel) by domains *(default: enabled)*

## Whitelist / Blacklist

* You are able to add domains/expressions in this section
* You also have the options to clear lists and/or bulk import a line-separated list of domains
* [**More info on domain lists here**](./Domain-Lists).

## Import / Export Settings + Lists

* If you want to keep a backup of your settings and lists, you can copy the "Export" contents into a text file
* Simply copy the contents and paste them into the "Import" box and click on Import