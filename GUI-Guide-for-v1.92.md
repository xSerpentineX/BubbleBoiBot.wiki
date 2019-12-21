### Delay
"Delay" is the amount of time it takes *between* each .bat file in the exec folder from running the bot on its respective port and works with "start times". Delay is measured in milliseconds and can be set to the values; 250ms, 500ms, 750ms, 1000ms and 1250ms. The code that delay uses is: `t.sleep((delay / 1000))`. This code divides the delay value by 1000, making the program wait for however many seconds is meant to be specified, instead of waiting for 250 - 1250 real seconds.


### Hidden
"Hidden" is a option represented by a boolean value of true or false (on or off). It makes the bot run in the background of your computer, rather than displaying it in the task bar. The code that it uses is:
```
SW_HIDE = 0
    info = subprocess.STARTUPINFO()
    info.dwFlags = subprocess.STARTF_USESHOWWINDOW
    info.wShowWindow = SW_HIDE
    subprocess.Popen(cmd, startupinfo=info)
```

### Start Times
"Start Times" is how many times each .bat file individually in the exec folder is ran. It can be set to the values; 1, 2, 3, 4, 5 or 6. The code that it uses is:
```
cmd = "exec\loop5001.bat"
for x in range(start_times):
    SW_MINIMIZE = 6
    info = subprocess.STARTUPINFO()
    info.dwFlags = subprocess.STARTF_USESHOWWINDOW
    info.wShowWindow = SW_MINIMIZE
    subprocess.Popen(cmd, startupinfo=info)
    t.sleep((delay/1000))
```

### Colour Theme:
"Colour Theme" is a group of options that define what colours the bot command lines will be. It is a cosmetic option and can be set to the values; emerald (green), fire (red), ocean (blue), storm (dark yellow/cyan), candy (magenta and yellows), desert (gold and whites), plain (just white). Dark mode is also a feature. Dark mode can be turned on by checkbox and makes the colours set to `dim` instead of `bright` in `settings.json`. The code that it uses is:
```
if colour_theme == 'ocean':
    self.ocean_radio.setChecked(True)

if self.ocean_radio.isChecked():
            colour_theme = 'ocean'
```
(Code found at different parts of program).


### Join Settings
Bot Name is a text-based option. It will run the bot with the username specified here. Language is a text-based option. it will run the bot on the server specified here (i.e English, Spanish). Titles must be capital. Port to attack is a group of options that tell the bot what port to run on (skribbl.io uses three ports; 5001, 5002 and 5003). It can be set to the values; Port 5001, Port 5001, Port 5003 and Port All. Setting it to part all runs each port for each start time. The maximum amount of bots runable per PC is 18 (6 (start up = 6)* 3 (port all)). Random avatar is a checkbox option that tells the bot whether it should enter without an avatar, or with a random avatar. Join Code is used to join private games. **To find out how to join Private Games,** [Click here](https://github.com/TheLoveableBananaNoodle/BubbleBoiBot/wiki/How-to-join-a-private-game-for-v1.92)**!**

### Spam Settings
Spam Server is a checkbox option and toggles spamming the server. Message Link Filter converts the spam message so all full stops (periods) are replaced by commas. This stops skribbl.io from blocking link spam. Spam Message is a text-based option. It will run the text specified here.

### Drawing Settings
"Shuffle" is a checkbox option. It determines whether the bot draws from left to write, or draws random pixels across the screen. "Random image from images folder." is a checkbox option as well. It determines whether to use a specific image stated in "Image Path" or to just choose any random image from the images folder when drawing. "Image Path" is a text-based option. If random image is unchecked, it will draw the image specified here. Extension must be included (BubbleBoiBot is wrong, but BubbleBoiBot.jpg is correct). Drawing algorithm has two options, "cluster" or "yliluoma". Cluster is recommended. It has an average quality (in other words, it can be worked out what it has drawn" and is fast. Yliluoma is not recommended. It has improved quality but is incredibly slow to start drawing and draw itself.

### Search Settings
"Search" is a checkbox option. It determines whether the bot will join and leave lobbies until it finds a username. **You should use a VPN here to stop skribbl.io halting your connections only 1 bot per port, reducing the max number of bots ran by you from 18 to 3.** "Username to search for" is a text-based option. This is where you specify the username. It is CASE and $YMB0L sensitive.