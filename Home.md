## What is YouTube Center?
YouTube Center is a userscript designed to expand the functionality of YouTube. It includes the ability to download the video you're watching, auto selecting your preferred video quality and much more.

[[List of all the features|Features]]

Information about the developer version of YouTube Center can be found [here](https://github.com/YePpHa/YouTubeCenter/wiki/Developer-Version).

## FAQ
You can find the FAQ [here](https://github.com/YePpHa/YouTubeCenter/wiki/FAQ).

## Download
YouTube Center is hosted on http://userscripts.org, but mirrors are also available. YouTube Center has also been compiled to extensions for Firefox, Chrome, Opera, Safari and Maxthon.

It's also possible to download from [Bitbucket](https://bitbucket.org/YePpHa/youtube-center/downloads).

### Userscript
Standard: [userscripts.org](http://userscripts.org/scripts/show/114002)<br />
Mirror: [Dropbox](https://dl.dropboxusercontent.com/u/13162258/YouTube%20Center/YouTubeCenter.user.js)<br />
Mirror: [Mega](https://mega.co.nz/#!I0sAyK4D!SUj4QDyTXRh8q0q61fCDLQX9L_kgvbF3I8xm-J2DyNc)<br />
Mirror: [Box](https://app.box.com/s/ximen74imrxzvqqiaaze)

### Firefox Extension
AMO (Awaiting approval): https://addons.mozilla.org/en-us/firefox/addon/youtube-center/<br />
Mirror: [Dropbox](https://dl.dropboxusercontent.com/u/13162258/YouTube%20Center/YouTubeCenter.xpi)<br />
Mirror: [Mega](https://mega.co.nz/#!5pMQBY7Q!UVxkj3UnYCAK5odoP3IHFkMBkX4n9Pf0S_GRAj2NFW8)<br />
Mirror: [Box](https://app.box.com/s/x739qbqwb0flkjtrzqnf)<br />
Mirror: [![cb-firefox](http://www.computerbild.de/downloads/1422105/cb_logo_100.jpg)](http://www.computerbild.de/download/YouTube-Center-fuer-Firefox-8759763.html)

### Chrome & Opera 15+ Extension
This is for both Chrome and Opera.

Opera Extension Page: https://addons.opera.com/en/extensions/details/youtube-center/<br />
Mirror: [Dropbox](https://dl.dropboxusercontent.com/u/13162258/YouTube%20Center/YouTubeCenter.crx)<br />
Mirror: [Mega](https://mega.co.nz/#!h1VxjLKQ!TBw0QWaoeAlJBhzYFkjKzi-JxtN16VEZF8rLEXWGA1E)<br />
Mirror: [Box](https://app.box.com/s/fmh1qvg1adlplcy8kdig)<br />
Mirror: [![cb-chrome](http://www.computerbild.de/downloads/1422105/cb_logo_100.jpg)](http://www.computerbild.de/download/YouTube-Center-fuer-Chrome-8759771.html)

### Opera 14 or older Extension
Mirror: [Dropbox](https://dl.dropboxusercontent.com/u/13162258/YouTube%20Center/YouTubeCenter.oex)<br />
Mirror: [Mega](https://mega.co.nz/#!9xdEVKxT!Pz7XI2ufyIp_m4uzgTN750i-pplfRWe_Ey7DCOXHreo)<br />
Mirror: [Box](https://app.box.com/s/u8y37rwq0ncvk2hjnqm6)

### Safari Extension
Mirror: [Dropbox](https://dl.dropboxusercontent.com/u/13162258/YouTube%20Center/YouTubeCenter.safariextz)<br />
Mirror: [Mega](https://mega.co.nz/#!5otRRajD!QUU3mm4dE0Czh1Q3RgHsiy9CTxEnxALi3yKRGyl8pbA)<br />
Mirror: [Box](https://app.box.com/s/xh11j8bb8ndoqwrw05iz)

### Maxthon Extension
Extension Page (Maintained by KDASOFT): http://extension.maxthon.com/detail/index.php?view_id=1201<br />
Mirror: [Dropbox](https://dl.dropboxusercontent.com/u/13162258/YouTube%20Center/YouTubeCenter.mxaddon)<br />
Mirror: [Mega](https://mega.co.nz/#!FtlUwZzC!PvkC1HVUpmybjh7bGC0GpENkGahooKZQrd3n3hgQtB0)<br />
Mirror: [Box](https://app.box.com/s/zzraovhneoumpqb5ht9q)

### Internet Explorer
[How to install YouTube Center on Internet Explorer](https://github.com/YePpHa/YouTubeCenter/wiki/How-to-use-YouTube-Center-with-Internet-Explorer)

## Latest Changelog
* Added option to have a gridview for the collections too (related to the `Grid subscriptions` option).
* Added option to change the URL of the YouTube logo.
* Added option to hide the text of the repeat button.
* Added YouTube Experimental tab to the debug category. In that tab it is possible to select the available YouTube layouts.
* Added prefix and suffix to range elements in the settings.
* Added option to choose to only view the highest quality for either DASH or non-DASH formats in the Video Thumbnail.
* Added a save notification in the settings. It is located in the right bottom corner.
* Added an option to add a darker background behind the player.
* Added an option to change the height of the rating bar for both the video thumbnail and the one below the player.
* Added a lazy load option for the country flags. So it will only load the country data when it's needed and not everything all at once.
* Added Antarctica flag. Note that Antarctica don't have an official flag. So the flag that is used is [The Graham Bartram design](http://en.wikipedia.org/wiki/Flags_of_Antarctica#Graham_Bartram).
* Added color presets to the color picker.
* Added option to cange the color of the rating bar.
* Added core functionality for subtitle download.
* Added core functionality for comment filtering.
* Added a warning when the `Click through` option is enabled and the opacity of the overlay is 90% or over.
* Added the ability to scroll up to exit the `Fullscreen Top Player`.
* Added an option to enter the `Fullscreen Top Player` when a video has been started.
* Added an option to exit the `Fullscreen Top Player` when a video has been paused.
* Added an option to exit the `Fullscreen Top Player` when a video has ended.
* Added an option to prevent the player from switching to the `Share` tab when the video has been liked. This includes setting it to switch to another tab.
* Tweaked the quality selector to have two separate methods for the HTML5 player and the flash player, because they each use different methods.
* Tweaked te filename tags to have the prefix `0` for numbers from 0 to 9.
* Tweaked the ads removal a little.
* Tweaked the `Fullscreen Top Player` feature to better detect scrolls. This fixed the issue with smooth scroll including when the mode is activated it will not show a scrollbar.
* Fixed an issue where YouTube Center didn't work as intented in Scriptish (Scriptish is not recommended, use the add-on or Greasemonkey).
* Fixed removal of the endscreen.
* Fixed the HTML5 player where the video wouldn't fill the whole player.
* Fixed the comments.
* Fixed the SPF
* Fixed an issue with the new experimental layout.
* Fixed the error message appearing on the video thumbnails.
* Fixed YouTube embedded videos compability.
* [Chrome Extension] Added an option button, which will go directly to the YouTube Center settings.
* [Firefox Extension] Fixed an issue where YouTube Center didn't work when the cookies has been disabled.
* [Firefox Extension] The Firefox extension is now restartless.
* [Firefox Extension] Added translators to the install.rdf file.
* [Firefox Extension] Added an option button in the add-ons page, which will go directly to the YouTube Center settings.

[[Previous Changelogs|Changelog]]