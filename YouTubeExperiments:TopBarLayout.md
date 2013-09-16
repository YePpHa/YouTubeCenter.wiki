To activate the new experimental layout you just have to follow these steps:

The very first step is to go to [YouTube](//www.youtube.com/).

Second you need to open your developer console. Opening your developer console is different from each browser.<br />
In Firefox the shortcut is ```CTRL + SHIFT + K```.<br />
In Chrome the shortcut is ```CTRL + SHIFT + J```.<br />
If you're using another browser try searching for how to open your developer console on Google.

Thereafter you just have to enter the following code into the console and press enter to run the code:
```JavaScript
document.cookie="VISITOR_INFO1_LIVE=Gapj9bz_H8M; path=/; domain=.youtube.com";window.location.reload();
```

Then the page will refresh and you will have the new experimental layout.

To switch back to the standard layout you do the same as before. You go to your developer console and instead of the code before you just have to enter this instead:
```JavaScript
document.cookie="VISITOR_INFO1_LIVE=; path=/; domain=.youtube.com";window.location.reload();
```
And you should be back to the previous design. If it didn't work the first time just do it again.

###Notice
I've moved the YouTube Center settings. You can now find a link to activate the settings in the "cog" menu. I only did this to test how it would look and feedback is welcome.<br />
<img src="http://i.imgur.com/VlL7CIK.png" />

Also the width of the content has been changed to 1003px so be sure if you're using "Fit To Content" to change its width from 945px to 1003px.

[Forum Discussion](http://userscripts.org/topics/128858)