<h2>v1.0.7.x - "I Can't Believe It's Not Butter!"</h2>
<ul>
		<li><b>v1.0.7.9 -</b><ul>
			<li><strong>Announcement: <a href="https://github.com/andryou/scriptsafe/issues/29" target="_blank">changes to ScriptSafe updates</a></strong></li>
			<li>Significant performance increase, due to improved list checking (how significant? <a href="https://github.com/andryou/scriptsafe/issues/15#issuecomment-224732853" target="_blank">Check it out!</a>)</li>
			<li>Added new option: <b>Paranoia Mode</b> - block allowed domains on unknown tabs <i>(default: disabled)</i><ul>
				<li>Feel free to enable this option for added security, and uncheck if you prefer to browse without it</li>
				<li>This is disabled by default as it changes how ScriptSafe behaves up until now</li>
				<li>I personally recommend enabling it</li>
			</ul></li>
			<li>Smart grouping of domains in the panel based on parent domain</li>
			<li>Added support for recognizing and filtering new tab pages</li>
			<li>Minor fixes to hotkey function, options page, and panel</li>
			<li>Better distinction between webbugs and images</li>
			<li>Updated unwanted content providers list</li>
		</ul></li>
		<li><b>v1.0.7.8</b> -<ul>
			<li>Updated list searching to eliminate noticeable lag when browsing if you have a large whitelist/blacklist</li>
			<li>Reverted update change to "Respect Same-Domain" behaviour; while I had good intentions, it required you to allow a page to load which would allow it globally</li>
			<li>If experienced issues with panel opening previously, it should now open more consistently and entirely</li>
			<li>Improved IPv6 compatibility</li>
			<li>Updated unwanted content providers list</li>
		</ul></li>
 	<li><b>v1.0.7.7</b> - <ul>
			<li>Added hotkey support (I have to admit, I'm in love with this feature):<ul>
				<li><b>Temporarily allow/block all resources for a current tab <i>(default: CTRL+SHIFT+S)</i></b></li>
				<li><b>Remove temporary permissions for a current tab <i>(default: CTRL+SHIFT+R)</i></b></li>
				<li><b>Remove all temporary permissions <i>(default: CTRL+SHIFT+Q)</i></b></li>
				<li>To set-up/configure the hotkeys: go to Chrome Settings, Extensions, and click on Keyboard Shortcuts at the bottom of the page</li></ul>
			</li>
			<li>Added option to hide update notifications (on this note, I will push updates less frequently due to feedback, my apologies)</li>
			<li>Made revoking temporary permissions more granular (for current page OR entire session; previously it would clear the entire session's temporary permissions)</li>
			<li>Improved panel appearance and behaviour</li>
			<li>Reduced redundancies in the core logic (which should boost performance)</li>
			<li>Improved whitelisting of unwanted domains when in "Relaxed" mode</li>
			<li>Made "Respect Same-Domain" behaviour more secure; now requires you to allow/temporarily allow a blocked page in order for it to load same-domain elements</li>
			<li>Fixed syncing</li>
			<li>Updated unwanted content providers list</li>
			<li><b><abbr title="Too long; didn't read">TL;DR</abbr>: added hotkeys, option to hide update messages, more secure, better looking and faster (with fixed syncing)</b></li>
		</ul></li>
 	<li><b>v1.0.7.4-6</b> - noticeable performance increase, greatly reduced unwanted content providers false positives, improved ScriptSafe panel display, updated links to point to new documentation on Github (.5 = minor fixes for panel and trusting a domain; .6 = polished panel display)</li>
 	<li><b>v1.0.7.3</b> - tweaked panel behaviour and handling of scenarios (e.g. whitelisting a temp. allowed domain), added check in ScriptSafe panel if ScriptSafe auto-updated to alert user to refresh the tab</li>
 	<li><b>v1.0.7.2</b> - better blocking (whitelisted domain resources loaded on a blacklisted domain will be blocked), more overall performance improvements, reduced ScriptSafe panel code by almost 20% while further tweaking its performance, and addressed a sporadic bug where the panel occasionally wouldn't completely display</li>
 	<li><b>v1.0.7.1</b> - optimized ScriptSafe panel performance, fixed one-time whitelist/blacklist update (for trusted/distrusted domains), and also from this version onwards ScriptSafe will notify you it will wait for a browser restart in order to auto-update</li>
 	<li><b>v1.0.7.0</b>:
<ul>
 	<li>significant performance improvements from a major overhaul of the core domain matching logic and other tweaks throughout ScriptSafe</li>
 	<li>domain whitelisting/blacklisting now supports basic regex: entire domain, wildcard, and single character matching (more info in Options page - you may want to revisit your whitelist/blacklist and revise accordingly)</li>
 	<li>added IPv6 address whitelist/blacklist support (e.g. [2001:4860:0:2001::68] - must contain square brackets)</li>
 	<li>added a check and notification in the Options page if WebRTC Protection isn't supported by the current Chrome version</li>
 	<li>allowed XMLHTTPREQUEST items are now listed in the ScriptSafe dialog to allow for blacklisting</li>
 	<li>added option to control all XMLHTTPREQUEST items</li>
 	<li>reduced pre-specified whitelist to just "*.googlevideo.com" (for basic YouTube support). Rationale: it should not be up to anyone to predefine what is "acceptable" to load. With the update to the domain matching logic, matching is now more reliable.</li>
 	<li>updated sync notifications to use the new chrome.notifications API</li>
 	<li>updated unwanted content providers and antisocial lists</li>
 	<li>updated core logic so that if there are any whitelist/blacklist conflicts, the whitelist is applied first</li>
</ul>
</li>
</ul>
<h2>v1.0.6.x - "We Feel Safe in a Dangerous Place"</h2>
<ul>
 	<li><b>v1.0.6.19</b>: added WebRTC Protection - requires Chrome v48 or newer ("Protect Local IP" by default; visit Options page for additional choices), overall code and performance optimization, updated unwanted content providers and antisocial lists, updated jQuery to latest version (2.2.4), updated browsers and operating systems (for the User-Agent Spoofing option), moved project to Github and updated the links within ScriptSafe accordingly</li>
 	<li><b>1.0.6.17</b>: implemented true inline script blocking (credits to gorhill and the HTTP Switchboard project)</li>
 	<li><b>1.0.6.16</b>: fixed minor bugs (thanks vnagarnaik again!)</li>
 	<li><b>1.0.6.15</b>: addressed high CPU/RAM usage (thanks vnagarnaik!), updated and optimized the Unwanted Content Providers blacklist, which should fix many of the false positives reported, optimized webbug blocking capabilities, fixed issue where the raw HTML code of NOSCRIPT elements were being displayed, added a tab data cleanup function to run every 10 minutes to free up unused memory, fixed duplicate confirmation messages on Option page, minor tweak to button colours in popup widget, minor code optimizations</li>
 	<li><b>v1.0.6.13</b>: improved ScriptSafe popup widget to not group ordinary blocks with antisocial/unwanted matches (e.g. apis.google.com/js/plusone.js vs the "card" and "payment" APIs also under the apis.google.com domain)</li>
 	<li>v1.0.6.12: fixed whitelist/blacklist site modification issue in Options page (<a href="https://code.google.com/p/scriptno/issues/detail?id=157" target="_blank">issue #157</a>)</li>
 	<li>v1.0.6.11:
<ul>
 	<li>optimized filtering speed (slightly refactored the main blocking function)</li>
 	<li>improved blocking of Unwanted Content Domains and Antisocial domains</li>
 	<li>for blocked iframes, a blank page will be loaded instead of the "This web page was blocked by an extension" error page</li>
 	<li>added a few more domains to the Antisocial list (e.g. Google+)</li>
 	<li>fixed image blocking (<a href="https://code.google.com/p/scriptno/issues/detail?id=20" target="_blank">issue #20</a> (thanks drdaeman))</li>
 	<li>more reliable blocking of inline scripts (<a href="https://code.google.com/p/scriptno/issues/detail?id=161" target="_blank">issue #161</a>)</li>
 	<li>removed two sites from the unwanted content providers list (passport.baidu.com and rottentomatoes.com) (<a href="https://code.google.com/p/scriptno/issues/detail?id=96" target="_blank">issue #96</a>)</li>
 	<li>fixed "Disable" bug (<a href="https://code.google.com/p/scriptno/issues/detail?id=112" target="_blank">issue #112</a>)</li>
 	<li>there were some syncing bugs that caused whitelists/blacklists to be cleared, which all should be fixed in this version (v1.0.6.11). Whitelist/blacklist syncing was a dream of mine for this extension and I was admittedly too eager to share it with you when I had it working. I have included a button in the Options page to hopefully restore your whitelist/blacklist; it has worked for a few users, but I cannot guarantee it will work in every case.</li>
</ul>
</li>
 	<li>v1.0.6.10: made syncing more robust (tested extensively between my two PCs); added an option to be notified when settings are synced <b>from</b> your Google account; tweaked popup widget "Clear" button behaviour; fixed minor bug in Options page (when removing a domain from a whitelist/blacklist)</li>
 	<li>v1.0.6.9: fixed syncing issue by adding a check (user setting); miscellaneous bug fixes; note: <a href="https://code.google.com/p/scriptno/issues/detail?id=153" target="_blank">syncing does not seem to be working for MacOS</a></li>
 	<li>v1.0.6.8: fixed major bug where whitelist/blacklist would seem to be "erased". Created a built-in restore process to restore your lists. My sincere apologies everyone.</li>
 	<li>v1.0.6.5: fixed a minor potential issue with importing synced whitelists/blacklists into ScriptSafe</li>
 	<li>Implemented <a href="https://code.google.com/p/scriptno/issues/detail?id=129" target="_blank">webbugs patch from martin.b</a></li>
 	<li>Fixed issue where the close button in the ScriptSafe details popup won't close the popup</li>
 	<li>Streamlined syncing to take up significantly less nodes</li>
 	<li>Improved support for the syncing of very large blacklists/whitelists</li>
 	<li>Added a notification pop-up that will appear in the bottom-right corner of your screen when your settings have been successfully synced (you can disable this in the Options page)
<ul>
 	<li>Note: this WILL NOT show when settings have been synced FROM your Google Account, only TO, to prevent headaches ;)</li>
</ul>
</li>
 	<li>Added the ability to force Settings Syncing TO and FROM your current device in the Options page</li>
 	<li>Auto-syncing will occur 30 seconds after the last settings/whitelist/blacklist update in order to ensure compliance with the rate limits Google has set (10 per minute and 1,000 per hour)</li>
 	<li>Added <b>maps.gstatic.com</b> to the default whitelist for new users for Google Maps Streetview support (if you're an existing user, feel free to add this to your whitelist; it's not in my intention to forcefully whitelist things for you!)</li>
 	<li><b>v1.0.6.3: renamed to "ScriptSafe" from "ScriptNo"</b>
<ul>
 	<li>New Features:
<ul>
 	<li>Cross-Device Settings Syncing - ScriptSafe now automatically syncs your settings across all of your devices (if enabled of course!) (Default: Enabled)</li>
</ul>
</li>
 	<li>Updates:
<ul>
 	<li>Code rewritten to use the new Manifest version 2 standards enforced by Google</li>
 	<li>Unwanted content domains list updated (domains compiled and optimized from <a href="http://winhelp2002.mvps.org/hosts.htm" target="_blank">MVPS HOSTS</a>, <a href="http://hosts-file.net" target="_blank">hpHOSTS (ad / tracking servers)</a>, <a href="http://pgl.yoyo.org/as/policy.php" target="_blank">Peter Lowe's HOSTS Project</a>, <a href="http://www.malwaredomainlist.com/" target="_blank">MalwareDomainList.com</a>, and <a href="http://mirror1.malwaredomains.com/files/immortal_domains.txt" target="_blank">DNS-BH – Malware Domain Blocklist</a>)</li>
 	<li>Default whitelisting of Gmail and YouTube for new installations only (to be less disruptive for new users)</li>
</ul>
</li>
</ul>
</li>
</ul>
<h2><strong>Pre-Syncing Capabilities</strong></h2>
v1.0.6.2 - Saturday, February 18, 2012
- fall-back to previous blocking methods implemented =&gt; no more requirement to be using Chrome v17 *nod to the KNOS Project*. Don't worry, the new reliable blocking features using the new APIs will still work, if supported!
- addresses issues 64, 66, 72, and 73
- able to set custom referrer values now
- added FAQs link to tab popup
- minor tweaks to Options page and tab popup

v1.0.6.1 - changelog missing...

v1.0.6.0 - Wednesday, February 15, 2012
-Faster and more reliable blocking (webRequest and contentSettings APIs). Subsequently, the minimum Chrome version requirement to use ScriptNo is now v17.0.
-Less memory usage (no exact quantity, but it seems to be a significant decrease)
-Truly blocks inline scripts
-New features:
--Block Unwanted Cookies - block cookies from being set by domains in the unwanted content domain list (Default: Enabled)
--User-Agent Spoof - spoof your browser and operating system (Default: Disabled)
--Referrer Spoof - spoofs the referrer for all requested resources (options: Same Document, Same Domain, Off) (Default: Same Domain)
--Block Cross-Domain XML - block cross-domain XML HTTP Requests (Default: Enabled)
-Shows why a domain has been blocked in the tab widget (e.g. "Unwanted" or "Antisocial")
-Fixed Issues 42, 46, 49, 59, and 60
-Updated unwanted content domains list (domains compiled and optimized from MVPS HOSTS, hpHOSTS (ad / tracking servers), Peter Lowe's HOSTS Project, MalwareDomainList.com, and DNS-BH – Malware Domain Blocklist)
-Some code and interface polishing
-Made "Disable and Remove &lt;NOSCRIPT&gt;" disabled by default
<h2>v1.0.5.x - "We don't need no stinkin' site garbage!"</h2>
v1.0.5.52 - Thursday, December 8, 2011
-updated Options page to automatically strip out "http:// and "https:// when adding domains to the whitelist/blacklist
-updated unwanted content domain list
-addressed "Bulk Session Allow/Block" bug (Issue #4)
-updated WebRequest API references in Experimental build to point to chrome.WebRequest

v1.0.5.50 - Thursday, December 1, 2011
-updated unwanted content domain list
-minor code clean-up
-added update notification page

v1.0.5.48-1.0.5.49 - Tuesday, November 15, 2011
-chrome-extension:* will not appear in the "Allowed" list
-Experimental Version:
--added option to block cross-domain XML HTTP Requests
-fixed user-agent/referrer/cookie spoofing/blocking
--minor optimizations made
--browser user-agent not spoofed on whitelisted domains and in the Chrome Webstore
^ all this translates into preparation for when the WebRequest and ContentSettings APIs are made stable

v1.0.5.47 - Monday, November 14, 2011 (back from my trip!)
-updated to jQuery 1.7
-fixed "Clear" button behaviour in tab widget
-partial workaround to play nicely with other Chrome extensions (bypasses "chrome-extension:*"; not working fully (yet))
-updated unwanted content domain list

v1.0.5.46 - Sunday, October 2, 2011
- changed priority between whitelist/blacklist (made blacklist first priority)

v1.0.5.45 - Saturday, October 1, 2011
-fixed Trust button in tab popup
-added "Distrust" button
-minor tweaks to tab popup and Options page
-updated unwanted content domain list

v1.0.5.42-1.0.5.43 - Thursday, September 29, 2011
-Options page:
-added "Block Top-Level" option to Blacklist items [Issue #12]
-renamed "Trust" to "Trust Top-Level" [associated with Issue #12]
-fixed issue when deleting domains (previously it would delete other similar entries) [Issue #11]
-enhanced the behaviour when adding wildcarded domains ("*.asdf.com") to detect if other entries already exist for the domain and prompt the user if they would like to remove those entries (as they would be redundant with the addition of the wildcarded domain)
-minor enhancement in notifications and Import slidedown
-updated unwanted content domain list

v1.0.5.41 - Wednesday, September 28, 2011
-maintenance update =&gt; updated unwanted content domain list

v1.0.5.40 - Friday, September 9, 2011
-fixed minor unwanted content blocking issue
-corrected allow/block for session behaviour when clicked
-added revoke all temporary permissions functionality and button to tab widget
-updated unwanted content domains list

v1.0.5.39 - Thursday, September 8, 2011
-fixed "Trust" behavior for trusted no-domain urls

v1.0.5.36-1.0.5.38 - Wednesday, September 7, 2011
-v1.0.5.38 - potentially fixed no-domain issue
-ability to sort URLs (tab widget + options page) by domain
-updated unwanted content domain list

v1.0.5.31-1.0.5.35 - Tuesday, September 6, 2011
-bug-fix mania and yes, I'm still alive! (respect same-domain vs blacklist bug ( -removed "s" search keyword feature (for now, until Chrome supports the ability to make this toggleable)
-updated unwanted content domain list
-will continue to look into other reported bugs and also deciding on setting up a code repository and/or a forum. Chrome Web Store is clearly not making the cut. (Update: created: http://code.google.com/p/scriptno/)

v1.0.5.30 - Friday, August 26, 2011
(the Chrome Gallery commenting system is definitely broken)
-updated the unwanted content list with the latest domains

v1.0.5.29 - Thursday, August 25, 2011
-fixed bug where domains that exist in the unwanted domains list will always have Javascript disabled, even if in Relaxed mode and the domain is allowed
-updated the unwanted content list with the latest domains
(PS: is it just me or is the Chrome Gallery commenting system broken?)

v1.0.5.28 - Wednesday, August 24, 2011
-added new feature to quick-search privacy-conscious search engines! To use, type "s" in the address bar, press space, then type your query. You can set your default search engine in the Options page.

v1.0.5.24-1.0.5.27 - Tuesday, August 23, 2011
-v1.0.5.27 - added quick "Enable/Disable ScriptNo" button in tab options popup; added new option: "Page Link Opening Behaviour" (choices: -Unchanged-, Same Tab, New Tab)
-v1.0.5.26 - updated the unwanted content list with the latest domains
-possibly fixed a reported bug for Chrome on OS X regarding the tab options popup
-renamed "Whitelist/Blacklist/Bypass" to "Allow/Deny/Temp." (for consistency)

v1.0.5.17-1.0.5.23 - Monday, August 22, 2011
-v1.0.5.21-1.0.5.23 - numerous bug fixes
-v1.0.5.20 - fixed issue with the relative-to-absolute function that was causing errors on sites like Grooveshark.com
-added ability to set Unwanted Content Blocking Mode: Relaxed or Strict (see "Overview" link for more information)
-added "Antisocial Mode", which will always remove social widgets/buttons, even if whitelisted
-updated unwanted content domains list and added more domains to the Antisocial list

v1.0.5.16 - Sunday, August 21, 2011
-created a "Quick Start" guide for ScriptNo on my blog; added "Quick Start" links to the tab options popup and options page
-renamed "Help" links to "Overview" (which points to another post on ScriptNo on my blog)

v1.0.5.12-1.0.5.15 - Saturday, August 20, 2011
-v1.0.5.15 - minor bug fixes
-v1.0.5.14 - added ability to import/export ScriptNo settings + lists
-minor bugfixes to allow proper handling of short-form URLs (e.g. URLs without "."s)

v1.0.5.10-1.0.5.11 - Friday, August 19, 2011
-minor bug fixes
-if "Always Block Unwanted Content" is ticked, it will now remove elements that exist in the domains blacklist even if the element(s) are unticked (e.g. IFRAME)
-updated domains blacklist (MVPS HOSTS, hpHOSTS (ad/tracking servers only), Peter Lowe's HOSTS Project, MalwareDomainList.com, and DNS-BH – Malware Domain Blocklist)
-now allows you to whitelist/blacklist short-form URLs (e.g. URLs without "."s)
-v1.0.5.11 - further optimized the domains blacklist to decrease file size and lookup times

v1.0.5.7-1.0.5.9 - Thursday, August 18, 2011
-renamed "Always Block Annoyances" to "Always Block Unwanted Content" to reflect increased scope of the option starting in this version
-if "Always Block Unwanted Content" is ticked, you will be blocking content from domains listed in MVPS HOSTS, hpHOSTS (ad / tracking servers only), Peter Lowe's HOSTS Project, MalwareDomainList.com, and DNS-BH – Malware Domain Blocklist (ad / tracking servers, malware providers, phishing sites) -v1.0.5.5 - added option to show/hide "Rating" button in tab popup (enabled by default); minor fixes to tab popup

v1.0.5.0-1.0.5.1 - Sunday, August 14, 2011
-"Bypass" is now session-based (lasts until you close Chrome)
-"Always Block Annoyances" now integrates pgl.yoyo.org's ad servers list
-sites that are blocked due to being an annoyance ("Always Block Annoyances" setting enabled) are now differentiated in the list by not having options to Allow/Deny/Bypass them
-improved tab options page for users who have Default Mode as "Allow"
-added "Help" links to tab popup and Options page (for a quick walkthrough of ScriptNo)
-v1.0.5.1 - added a few more sites to the annoyances blacklist
<h2>v1.0.4.x - "9001"</h2>
v1.0.4.x - "9001"

v1.0.4.1-1.0.4.2 - Saturday, August 13, 2011
-added ability to "Trust" domains (which will whitelist all subdomains for that domain)
-added more confirmation boxes to the Options page
-blocking made more reliable (removing unwanted content inserted after page load on whitelisted sites (e.g. webbugs and click-through referrer blocking))

v1.0.4.0 - Thursday, August 11, 2011
-added ability to block sending referrer data when clicking on external links that aren't whitelisted (adds the "rel='noreferrer'" attribute: http://www.whatwg.org/specs/web-apps/current-work/multipage/links.html#link-type-noreferrer)
-made blocking more bulletproof (against DOM updates, especially if &lt;SCRIPT&gt; isn't ticked)
-added quick links to the Options page and this page in the tab options popup
<h2>v1.0.3.x - "May the Force be with you"</h2>
v1.0.3.0-1.0.3.9 - Wednesday, August 10, 2011
-added ability (and option) to block webbugs (third-party images in &lt;noscript&gt; tags)
-minor code clean-up
-v1.0.3.3 - tweaked webbugs matching algorithm and added a few more urls to the annoyances blacklist
-v1.0.3.4-9 - beefed up webbugs blocking/removal: detects, blocks and removes third-party "invisible" imgs, objects, embeds, and iframes (if Remove Webbugs option is enabled of course)
<h2>v1.0.2.x - "It's dangerous to go alone! Take this!"</h2>
v1.0.2.2-1.0.2.4 - Tuesday, August 9, 2011
-fixed intermittent "ghost" tabs
-now lists blocked &lt;NOSCRIPT&gt; elements in the tab popup
-added option to block &lt;IMG&gt; elements
-fixed minor issue with Chrome Extension Gallery

v1.0.2.1 - Monday, August 8, 2011
-rebuilt blocking algorithm to work more reliably; should notice a slight speed boost
-added bulk whitelist/blacklist import feature (you can find it on the Options page)
-added "Always Block Annoyances" option to remove common widgets/analytics, even if whitelisted (disabled by default)
<h2>v1.0.1.x - "One Does Not Simply Click Into Mordor"</h2>
v1.0.0.4-1.0.1.6 - Sunday, August 7, 2011
-v1.0.1.6: now shows element type for blocked items (when hovered over)
-refactored and cleaned up code
-tab option popup doesn't close after you make a selection (you can set it to do so in options)
-added ability to see blocked AND allowed resources
-tweaked blocking algorithm to block unwanted resources even if you've whitelisted the overall domain (looks for third party resources that contain the current tab's domain or has itself repeated in the path and blocks them)
-todo: work on inline script mitigation

v1.0.0.3 - Saturday, August 6, 2011
- made it so the first item is the same domain (and bolded) in the list of blocked sites if applicable
- improved accuracy of algorithm (which fixes a bug with Facebook even if whitelisted)
- minor tweaks to options page for more clarity

v1.0.0.0-1.0.0.2 - Friday, August 5, 2011
- jump from v0.0.5 to v1.0.0.0 to reflect jump in functionality :) (v1.0.0.1 fixes a minor bug; v1.0.0.2 features an updated Options page (included links to my G+ and Twitter accounts) and minor appearance tweaks)
- granular control and view of resources (shows paths of ALL blocked resources when hovered over)
--allow/deny/bypass resources by domain
- todo: revamp options page! (focus thus far has been on functionality)

v0.0.1-0.0.5 - Wednesday, August 3, 2011
- first couple of "beta" releases

<script type="text/javascript">// <![CDATA[
isn't ticked)
-added quick links to the Options page and this page in the tab options popup

v1.0.3.x - "May the Force be with you"

v1.0.3.0-1.0.3.9 - Wednesday, August 10, 2011
-added ability (and option) to block webbugs (third-party images in
<noscript> tags)
-minor code clean-up
-v1.0.3.3 - tweaked webbugs matching algorithm and added a few more urls to the annoyances blacklist
-v1.0.3.4-9 - beefed up webbugs blocking/removal: detects, blocks and removes third-party "invisible" imgs, objects, embeds, and iframes (if Remove Webbugs option is enabled of course)

v1.0.2.x - "It's dangerous to go alone! Take this!"

v1.0.2.2-1.0.2.4 - Tuesday, August 9, 2011
-fixed intermittent "ghost" tabs
-now lists blocked

<NOSCRIPT> elements in the tab popup
-added option to block <IMG> elements
-fixed minor issue with Chrome Extension Gallery

v1.0.2.1 - Monday, August 8, 2011
-rebuilt blocking algorithm to work more reliably; should notice a slight speed boost
-added bulk whitelist/blacklist import feature (you can find it on the Options page)
-added "Always Block Annoyances" option to remove common widgets/analytics, even if whitelisted (disabled by default)

v1.0.1.x - "One Does Not Simply Click Into Mordor"

v1.0.0.4-1.0.1.6 - Sunday, August 7, 2011
-v1.0.1.6: now shows element type for blocked items (when hovered over)
-refactored and cleaned up code
-tab option popup doesn't close after you make a selection (you can set it to do so in options)
-added ability to see blocked AND allowed resources
-tweaked blocking algorithm to block unwanted resources even if you've whitelisted the overall domain (looks for third party resources that contain the current tab's domain or has itself repeated in the path and blocks them)
-todo: work on inline script mitigation

v1.0.0.3 - Saturday, August 6, 2011
- made it so the first item is the same domain (and bolded) in the list of blocked sites if applicable
- improved accuracy of algorithm (which fixes a bug with Facebook even if whitelisted)
- minor tweaks to options page for more clarity

v1.0.0.0-1.0.0.2 - Friday, August 5, 2011
- jump from v0.0.5 to v1.0.0.0 to reflect jump in functionality :) (v1.0.0.1 fixes a minor bug; v1.0.0.2 features an updated Options page (included links to my G+ and Twitter accounts) and minor appearance tweaks)
- granular control and view of resources (shows paths of ALL blocked resources when hovered over)
--allow/deny/bypass resources by domain
- todo: revamp options page! (focus thus far has been on functionality)

v0.0.1-0.0.5 - Wednesday, August 3, 2011
- first couple of "beta" releases