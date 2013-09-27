This page describes how to run a Dahu capture session, while running a session in a nested window using Xephyr. Typical use-cases include:

* You are running a Linux distribution X, and want to create a tutorial for a Linux distribution Y running on another machine.

* Your actual screen is very large, you want to run a capture on a smaller window. Then, Xephyr can fake a full-screen with any screen size.

# Set up

## Launch Xephyr on a 800x600 screen:

`Xephyr :2 -screen 800x600`

## Run a desktop session within the nested window (replace `gnome-session` with your favorite desktop manager, e.g. `startkde`, ...):

`DISPLAY=:2 gnome-session`

Alternative: run the session from a remote machine:

`DISPLAY=:2 ssh -X $host gnome-session`

# Run Dahu, within the nested screen

`DISPLAY=:2 dahu`

(dahu being a script launching the Dahu editor)