## What is YouTube Center?
YouTube Center is an userscript designed to expand the functionality of YouTube. It includes the ability to download the video you're watching, auto selecting your preferred video quality and much more.

[[List of all the features|Features]]

## Download
YouTube Center is hosted on http://userscripts.org, but mirrors are also available. YouTube Center has also been compiled to extensions for Firefox, Chrome, Opera, Safari and Maxthon.

It's also possible to download from [Bitbucket](https://bitbucket.org/YePpHa/youtube-center/downloads).

### Userscript
Standard: [userscripts.org](http://userscripts.org/scripts/show/114002)<br />
Mirror: [Dropbox](https://dl.dropboxusercontent.com/u/13162258/YouTube%20Center/YouTubeCenter.user.js)<br />
Mirror: [Mega](https://mega.co.nz/#!p8tTnTjI!A4MF6HQt1Dt5oAeTlKycnUIXQWI1vmzbe3B-bceWnGk)<br />
Mirror: [Box](https://app.box.com/s/fo6kb8xxivmph65arzmp)

### Firefox Extension
AMO (Awaiting approval): https://addons.mozilla.org/en-us/firefox/addon/youtube-center/<br />
Mirror: [Dropbox](https://dl.dropboxusercontent.com/u/13162258/YouTube%20Center/YouTubeCenter.xpi)<br />
Mirror: [Mega](https://mega.co.nz/#!A4U1jDrR!C93mfUYxwhhR-51D3S_S42SYF-852BBlVSGyNvMhb7k)<br />
Mirror: [Box](https://app.box.com/s/zs0joahxvfkgmaupl1s0)

### Firefox Legacy (Not recommended)
Mirror: [Dropbox](https://dl.dropboxusercontent.com/u/13162258/YouTube%20Center/YouTubeCenter-legacy.xpi)<br />
Mirror: [Mega](https://mega.co.nz/#!5tsEiDTL!Hlw_DBBthO3ye88ReNVgsUHZS_RLphPRkBEQvB8UUgw)<br />
Mirror: [Box](https://app.box.com/s/pykz2t4e72rk0na7nj52)

### Chrome & Opera 15+ Extension
This is for both Chrome and Opera.

Opera Extension Page: https://addons.opera.com/en/extensions/details/youtube-center/<br />
Mirror: [Dropbox](https://dl.dropboxusercontent.com/u/13162258/YouTube%20Center/YouTubeCenter.crx)<br />
Mirror: [Mega](https://mega.co.nz/#!AgUSyKTQ!N4kK50BcQTsLH7AdgcpA1iyvv91fUlECJ3vnA-9hxmA)<br />
Mirror: [Box](https://app.box.com/s/rt7n1oi6liiy64vcxcjf)

### Opera 14 or older Extension
Mirror: [Dropbox](https://dl.dropboxusercontent.com/u/13162258/YouTube%20Center/YouTubeCenter.oex)<br />
Mirror: [Mega](https://mega.co.nz/#!Nt1i0R5T!d7gLgkVsFvH-zGTHK0sDdxTLvO9u0ri-0h-_tSSEPQY)<br />
Mirror: [Box](https://app.box.com/s/ymcfm503uztohe485smt)

### Safari Extension
Mirror: [Dropbox](https://dl.dropboxusercontent.com/u/13162258/YouTube%20Center/YouTubeCenter.safariextz)<br />
Mirror: [Mega](https://mega.co.nz/#!g111kJSA!fuWco3iWt_m8Pf769kf_-0Hm-Q8xOmpp4-Lp0-XEAfc)<br />
Mirror: [Box](https://app.box.com/s/exbh5orug1106o6gkgvn)

### Maxthon Extension
Extension Page (Maintained by KDASOFT): http://extension.maxthon.com/detail/index.php?view_id=1201<br />
Mirror: [Dropbox](https://dl.dropboxusercontent.com/u/13162258/YouTube%20Center/YouTubeCenter.mxaddon)<br />
Mirror: [Mega](https://mega.co.nz/#!oxFgySaT!efPzHxXn-pWOVpHu14zJ-WDWGhlDfjmIt915p8C6M1c)<br />
Mirror: [Box](https://app.box.com/s/b2ofzk8pf6c4ra5hdzjn)

### Internet Explorer
[How to install YouTube Center on Internet Explorer](https://github.com/YePpHa/YouTubeCenter/wiki/How-to-use-YouTube-Center-with-Internet-Explorer)

## Latest Changelog
* All settings are reset. So that means that you have to reconfigure them.
* New settings.
* Settings are now synced between tabs.
* Only one instance of the player playing, where it will pause the other videos.
* Option to remove the play icon in the title.
* Remove Endscreen option will now work for HTML5 player.
* Enhanced the Placement: Move Elements option to display the border of the drop zone.
* Added animated thumbnails, which can be configred in the Video Thumbnail tab in the Settings.
* Added ability to force the player to be either the HTML5 player or Flash player.
* Added Prevent Tab Auto-Play/Prevent Tab Auto-Buffer/Prevent Tab Playlist Auto-Play/Prevent Tab Playlist Auto-Buffering.
* Added HTML5 feature, download, which will force the filename for the downloaded videos/audio to be what is specified in the settings.
* Added option to remove the Ticker. It's the blue bar, which appears at the top of the page at times.
* Added option to click through the lights off layer. Please note that this option may not work on all browser (http://caniuse.com/#feat=pointer-events).
* Added image on welcome dialog for the experimental topbar layout.
* Always Hide The Guide is now fixed and therefore will not hide the guide when not on the watch page (video page).
* Added callback for saveSettings (used when resetting the settings).
* Safari uses new method to store its settings.
* New Firefox addon, which will work on future versions of Firefox (v24+). This will mean that the settings needs to be reconfigured.
* The Chrome extension now stores its settings in a different way, which allows for the settings to be shared accross domains/protocols. This means that the settings needs to be reconfigured.
* Corrected domain change for an external MP3 service.
* Update Checker will not work if you're using an addon, which has been uploaded to addons.opera.com or addons.mozilla.org.
* Fixed bug where the player was not aligned correctly when the center page option was disabled or/and the resize was disabled.
* Fixed Like/Dislike button disappearing when moving buttons.
* Fixed the player at rare times will just become not aligned.
* Fixed SPF. It will now completely disable SPF.
* Fixed bug where the welcome screen appears in the embed videos.
* Fixed incompatibility issue with some scripts which removed the welcome screen and therefore watching videos became impossible.
* More bugs fixed...

[[Previous Changelogs|Changelog]]