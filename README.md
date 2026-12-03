# Adventure

A choose-your-own-adventure game made in [Twine](https://twinery.org/) (Harlowe 3.3.9 story format).

**Play it:** https://williamlmorrison.github.io/Claude-Twine/

## Files
- `index.html` — the game, published from Twine (Build → Publish to File). This is both the source and the page served by GitHub Pages.
- `assets/Background.png` — the outside/start scene (the default background).
- `assets/Background2.png` — the first room of the tower. Shown on passages tagged `Tower`.
- `assets/Background3.png` — the secret passage. Shown on passages tagged `Secret-passage`.

To change a passage's background, add or remove those tags on it in Twine. Untagged passages use `Background.png`.

## Updating
Edit the story in Twine, publish it to a file, and save that file over `index.html`.
To bring this version into Twine, use Library → Import and choose `index.html`.

## Party stats
**Party stats** and **Mute** buttons sit in the top-right corner of every passage (from the `header`-tagged passage `Party stats button`).
It opens the `Party stats screen` passage: your name, health and injuries (body model), each party member's health, and your items.
Friendship values and `$Loopnumber` are deliberately not shown.

- `$Party` lists who is with you right now, and the story updates it whenever the party splits up or regroups. When you write a scene where someone leaves or returns, set it there, e.g. `(set: $Party to (a: "Dusk", "Vylin"))`.
- Health bars use `$Youhealth` (max 15), `$Kinhealth` (40), `$Alkinhealth` (30), `$Duskhealth` (20), `$Dawnhealth` (20), `$Vylinhealth` (15).
- `$Larminjured`, `$Rarminjured`, `$Lleginjured`, `$Rleginjured` use **0** = fine, **1** = injured, **2** = badly injured.
  Resting (the `Rest recovery` passage, run when you leave camp) heals 1s but not 2s. A full heal from Dusk sets the limb back to 0.

## Music
The background music is started by the Story JavaScript (Story → Details → JavaScript in Twine), not by a passage.
It loops for the whole story, never restarts when you change passages, and resumes where it left off after a page reload.
Browsers don't allow sound until the player clicks or presses a key, so it begins on the first click.
The **Mute** button silences it without stopping it, and the choice is remembered on that browser.
