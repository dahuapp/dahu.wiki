# Tweaking presentation.dahu
## Finding the right slide

When playing the animation from a browser, you can right-click -> view image on the presentation. The name of the current background will appear in the URL bar of your browser. You can search for this name in your text editor to find which slide corresponds to this background image.

## Mouse animation after new background

By default, Dahu generates the mouse animation before the new background. This works well if you click before taking a screenshot (e.g. click to open a menu, and take the screenshot with the menu open). Sometimes, you want the opposite.

Edit the presentation.dahu file:
* In the "action" part, swap the `"type": "move"` and the `"type": "appear",` actions
* Make sure you didn't mess up the comma (comma between actions, but comma after the last one)
* Swap the `"trigger"` fields: the first should be `"onClick"` and the second `"afterPrevious"`

## Add links in the tooltip
Tooltips can contain arbitrary HTML code, including links. For example:

```json
		{
 		   "type": "tooltip",
		   "id": "s12-tip1",
		   "text": "End of presentation.<br /><a href=\\"..\\">Back to summary</a>",
		   "color": "#FFDDDD"
                }
```
Don't forget to escape the double-quotes (`\"`).

## "Next" button in tooltip
A "Next" button, like the one at the bottom of the presentation, can be inserted in a tooltip, like this:
```json
                {
 		   "type": "tooltip",
		   "id": "s5-tip3",
		   "text": "This is a button to continue: <button class=\\"next\\">Continue</button>",
		   "color": "#FFFFDD"
                }
```

# Issues and workarounds
## Preview does not work with Chromium
To run the preview with chrome, run chrome with `--allow-file-access-from-files` option.

(The presentation will work without this when ran from an HTTP server)

## The project doesn't load
Currently, if the JSon file contains a syntax error, the project fails to load. See the error trace on the output of Dahu (on a terminal or ~/.xsession-error)

# Capturing remote sessions

See [[Using Dahu with Xephyr (Full desktop in a nested window)]]