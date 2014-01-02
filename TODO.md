### Unconfirmed Bugs

* IE11 with WebM plugin installed causes the HTML5 player to not work.
* Flashblock + Embedded videos doesn't work.
* Grid Subscriptions Layout Issue with latest Firefox.
* HTML5 player loaded by default causes the "Prevent Auto-Play" to not work.
* "Auto Hide Bar" has been reported to be broken, but I haven't been able to confirm it.
* Restricted video in a playlist stops the whole autoplay + the width of the topbar of the playlist isn't correct.
* Ads are conflicting with the "Prevent Auto-Play" option. Reported to only occur sometimes.

### Confirmed Bugs

* Annotations are misplaced in the HTML5 player when the player size is different from the small and large player size (YouTube's default).
* #t=SECONDS doesn't work.
* [Might get fixed by YouTube] If player type is set to Flash and the current player type is HTML5 causes it to first rewrite the player when the video is playing (~1 second delay).
* There seems to be a bug where YouTube Center crashes the browser. It seems to be related to SPF and the recent changes YouTube have made to it.
* When you go to the next video in a playlist YouTube Center doesn't correctly modify the data.
* YouTube Center breaks the player if it's a saved live stream.
* If the comment flags are enabled it will lags a lot when it's loading the data.

### Features to be added

* Enable/Disable comments.
    * Separate the option for live and normal videos.
    * Make a button to quickly hide or show the comments.
* Option to only have the top player enabled and the normal player disabled.
    * Make an option to enable/disable the scrolling feature in the top player feature (only when the normal player is disabled).
* Add an option to control the caption (subtitles) load policy (cc_load_policy).
* Multiple options regarding watched videos. So that the user can specify how they want their watched videos to be shown on the page.
    * Add a red cross.
    * Add custom CSS.
    * ...
* Load watched videos from a online/local file/website.
    * Maybe make a kind of subscription like Adblock.
    * The file should be created by the users.
    * The file syntax should be the video ID separated by spaces, commas or new lines.
* Make the player be opened by a button in a new window.
* [HTML5 exclusive] Expand or hide the volume bar when certain conditions are met.
    * [Expand] On mouse over (enabled by default)
    * [Hide] On mouse over
    * [Expand] Always
    * [Hide] Always
    * [Expand] When video plays
    * [Hide] When video plays
    * [Expand] Fullscreen
    * [Hide] Fullscreen
* Add last.fm scrobbler.
* Add more external mp3 services
    * http://www.music-clips.net
    * http://convert2mp3.net/en
    * http://www.listentoyoutube.com/
* Keep the guide beside the player even when the player size is not aligned with the content.
* Select video quality based on the video category.
* Go to the video tab by default when at channels.
* Use full country names for the flags in the comments (might be a lot of work for the translators).
* Auto-Play the video after a certain percentage of the video has been loaded.
* Add option to enable force HTTPS (or HTTP if you like) on YouTube.
* Add an option to hide "Add Video To Watched Videos".
* Video Thumbnail
    * Select which qualities should be shown on thumbnails. So only like the 720p, 1080p and 1080p+ quality tag will be shown on the thumbnail.
    * Show amount of subs the author of the video has.
    * Show progress bar of the thumbnail's position in the video.
    * Show when thumbnails have finished loading (to see a smooth preview).
    * Button/link/menu to download the video.
    * Show date of when the video has been uploaded.
    * Change the height of the rating bar.
* The filename for downloaded videos revamped to include a better way to handle tags.
    * Include two digits (like 5 becomes 05 instead).
    * Don't use a thumbnail that will get stretched (quality of the thumbnail has to be greater than the element dimensions).
* Fetch download links for a whole playlist.
* Auto expand long video titles.
* Implement paged comments, auto load comments (infinite scrolling?), nested comments (http://userscripts.org/topics/130800).
    * Might implement this for other pages too.
* Reverse the playlist order or instead of playing the next video play the previous video.
* Ability to stop the video.
    * Button, shortcut and/or something else.
* Page Centering for specific pages.
* Button to toggle comments on or off.
    * Might make an option to permanent disable comments or something.
* Set an offset to the player size.
* Manager to remove elements from YouTube pages.
    * Disable info, like/share, video responses, comments, video suggestions column. Show just the video.
* Player Size Editor should include the use of decimals.
* Add option to use proxy tools with YouTube Center like proxfree.
* Add a new tab to the content which contains the uploaded videos of the author.
* Hide the content tabs
    * Add To
    * Statistics
    * Report
* Change the height of the rating bar below the player.
* Add new entries to the guide.
    * Favorites
    * Inbox
    * History
* Add fullwidth to the aspect ratio of the video (yt:crop=fullscreen).
* Set YouTube logo to go to whatever page you want.
* Set the homepage to go to a selected page.
* Revamp repeat feature.
    * Will include option to repeat from a range (or multiple ranges).
* Revamp download feature.
    * Include option to demux the DASH format to a normal and playable format on the computer (both audio and video).
    * Add an easy way to download subtitles (core is already implemented).
* Add shortcuts manager
    * Bind keys to do specific actions. Should be able to be bound to almost any YouTube Center feature.
* Turn off lights by clicking on white space.
* Add yt:bgcolor as an option. Syntax: yt:bgcolor=[abcdef0-9]{6}.
* [Two column view for subscription page.]
* Add changelog when a new version of YouTube Center has been installed.
* Focus the search field by default.
* Hide all feeds on the homepage.
* Filter videos on the page by specific conditions.