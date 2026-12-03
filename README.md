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

## Injuries and the Inventory
Clicking **Inventory** shows the `Inventory screen` passage: your items plus a body model that highlights injured limbs.
`$Larminjured`, `$Rarminjured`, `$Lleginjured`, `$Rleginjured` use **0** = fine, **1** = injured, **2** = badly injured.
Resting (the `Rest recovery` passage, run when you leave camp) heals 1s but not 2s. A full heal from Dusk sets the limb back to 0.
