### 1. Splash Screen ###

This is the screen that appears when the game is first started.

- Has logos, which fade in and out in turn.

After all the logos have faded in and out, or if a key is hit, jump to the Title Screen.

### 2. Title Screen ###

- Has parallax star background.
- Has occasional starship zoom by from left to right.
- Has name of the game, in box font.
- Has flashing "hit any key to start" message.
- Has no music or sound.

When key is hit, flashing message flashes faster, then logo and message disappear to transition into the Game Screen.

### 3. Game ###

- Has parallax star background.
- Every time a player joins, a sound is played, and they zoom in from the left.
- Any players who haven't joined yet have a flashing "hit any key to join".
- enemies are spawning as a function of how many players and max junk score
- if no button is touched at all for one minute, return to Title Screen.
- if all players die, it shows the highscores, flashes hit any key to continue, or one minute passes, returns to the title screen.
- if a player dies and they have a highscore (top ten), the game is paused and they
- if a player dies but other players are still going, they can always jump back in, just as 0 junk.