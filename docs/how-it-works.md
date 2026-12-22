[Back to the README](../README.md)

# How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/how-it-works-dark.webp">
  <img src="images/how-it-works-light.webp" alt="The loop: take a screenshot of the desktop with the emulator window, find the button picture on it with OpenCV, click its centre with the mouse; if the button is not there yet, look again for up to 3 seconds; after a click the game moves on and the next step starts">
</picture>

Every step of a task goes around this loop:

1. **Screenshot.** [mss](https://github.com/BoboTiG/python-mss) grabs every monitor as one picture, and
   it is turned gray.
2. **Find the button.** OpenCV's template matching slides the button picture from [`img/`](../img/) over
   the screenshot and scores each spot (1.0 is a perfect fit). The first spot scoring 0.7 or more, reading
   from the top, is the button.
3. **Click.** The [mouse](https://github.com/boppreh/mouse) package moves the cursor to the button's
   centre, clicks, and puts the cursor back.

If the button is not there yet, it takes another screenshot, for up to 3 seconds (some steps wait longer).
If it never shows up, that task stops and the next task starts.

## The daily routine

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/daily-routine-dark.webp">
  <img src="images/daily-routine-light.webp" alt="The three daily tasks step by step, each step shown with the button picture it looks for: free-gachapon (gachapon tab, normal tab, free 10-pull, OK), explorer (home, adventure, explore, EXP adventure, its quest twice, use 2 tickets, OK, 5 s for the animation, go to mana adventure, its quest, use 2 tickets, back to explore top), dungeon (home, adventure, dungeon, EXTREME V, skip, OK within 20 s). Also skip-scene, click-skip and home on request">
</picture>

A purple step is a tab: the script clicks it unless the page is already open, then checks that the page
did open. The picture is drawn from [`pcr_routine/routine.py`](../pcr_routine/routine.py), so it shows
exactly what the code does.
