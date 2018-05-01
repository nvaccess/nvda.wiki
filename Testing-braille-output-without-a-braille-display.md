When making changes that will impact Braille users, its I good idea to test that the output is as expected. If you do not have a Braille display this is still possible.

* Download and install the [Braille Viewer](https://gist.github.com/feerrenrut/73ec3ae46dda87effcb20d6e51a28551).
  * Install by downloading the `brailleViewer.py` file and placing it in your NVDA repo `source/brailleDisplayDrivers` directory, or for an installed copy: in `%appdata%/nvda/brailleDisplayDrivers`
* Run NVDA and select this Braille display by opening the NVDA menu then selecting Preferences, Braille Settings, then choosing "Braille Viewer"
* If you can not read the Braille displayed in the window, you can parse the output added to the NVDA log. As a suggestion, try using the following (*nix tools) command as a starting point:

```
tail -n 1000 -f nvda.log | grep --color=NEVER --line-buffered -i "^Braille regions text" | sed 's_Braille regions text:_ _'
```

**Note:**
You can create keyboard shortcuts to scroll the display via the "Input gestures" dialog.

