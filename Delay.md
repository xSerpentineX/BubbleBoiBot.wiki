Delay is the measurement of time between each new launch of a BubbleBoiBot on the port you have selected. In our python bot, the formula for working out the Delay of our bot is `time.sleep((delay / 1000))`. Our delay is measured in milleseconds and has the following options as radiobuttons:
- 250ms
- 500ms
- 750ms
- 1000ms
- 1250ms

Delay was first properly introduced as a GUI feature in BubbleBoiBot **v1.71**. It features along side two other options; hidden mode and start times. The original GUI was a `.batch`. Delay did not change at all until BubbleBoiBot **v1.8**, where it was the first option in the new GUI launcher, and had radiobuttons rather than input.

Here is an example of how delay works in the bot:
```
cmd = "exec\loop5003.bat"
    for x in range(start_times):
    SW_MINIMIZE = 6
    info = subprocess.STARTUPINFO()
    info.dwFlags = subprocess.STARTF_USESHOWWINDOW
    info.wShowWindow = SW_MINIMIZE
    subprocess.Popen(cmd, startupinfo=info)
    t.sleep((delay/1000))
```

