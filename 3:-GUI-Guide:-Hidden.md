Hidden is a mode that can activated by a boolean value (in this case activated by pressing a checkbox). When activated, it causes the python bots to upon hidden inside the task manager instead of being on the taskbar. It has two conditions; off and on.

Hidden was first properly introduced as a GUI feature in BubbleBoiBot **v1.71**. It features along side two other options; delay and start times. The original GUI was a `.batch`. Hidden did not change at all until BubbleBoiBot **v1.8**, where it was the second option in the new GUI launcher, and had a checkbox rather than input.

Here is an example of how hidden works in the bot:
```
if self.hidden_mode_checkbox.isChecked():
    hidden = True
else:
    hidden = False
```

