# Adventure

A choose-your-own-adventure game made in [Twine](https://twinery.org/) (Harlowe 3.3.9 story format).

**Play it:** https://williamlmorrison.github.io/Tower-Top/

## Files
- `index.html` — the game, published from Twine (Build → Publish to File). This is both the source and the page served by GitHub Pages.
- `assets/Background.png` — the outside/start scene (the default background).
- `assets/Background2.png` — the first room of the tower. Shown on passages tagged `Tower`.
- `assets/Background3.png` — the secret passage. Shown on passages tagged `Secret-passage`.

To change a passage's background, add or remove those tags on it in Twine. Untagged passages use `Background.png`.

The game actually loads `Background.webp`, `Background2.webp`, and `Background3.webp`: smaller copies of the PNGs (a few hundred KB instead of several MB) so the scenes appear right away. The PNGs are the originals to edit. If you change one, make a new `.webp` copy of it too (any image editor or an online PNG-to-WebP converter works), or change the matching `url(...)` in the story stylesheet back to the `.png`.

## Updating
Edit the story in Twine, publish it to a file, and save that file over `index.html`.
To bring this version into Twine, use Library → Import and choose `index.html`.

## Party stats
**Party stats** and **Mute** buttons sit in the top-right corner of every passage (from the `header`-tagged passage `Party stats button`).
It opens the `Party stats screen` passage: your name, health and injuries (body model), each party member's health, and your items.
Friendship values and `$Loopnumber` are deliberately not shown.

- `$Party` lists who is with you right now, and the story updates it whenever the party splits up or regroups. When you write a scene where someone leaves or returns, set it there, e.g. `(set: $Party to (a: "Dusk", "Vylin"))`.
- Health bars use `$Youhealth` (max 15), `$Kinhealth` (40), `$Alkinhealth` (30), `$Duskhealth` (20), `$Dawnhealth` (20), `$Vylinhealth` (15).
- Mana (MP) bars use `$Youmana` (max 10), `$Kinmana` (10), `$Alkinmana` (1), `$Duskmana` (30), `$Dawnmana` (10), `$Vylinmana` (15).
  Whenever Dusk casts (heals, lights the dark, counter-spells, seals a door, pulls away an illusion) the passage runs
  `(set: $Cost to 5)(display: "Dusk casts")` right after the line where he casts. The `Dusk casts` passage takes the MP; if he doesn't have
  enough, he drops to 0 MP, the rest comes out of his HP (never below 1), and a short line shows him straining. Use the same two lines
  in new scenes. For moments where the story says he's spent, use `(set: $Cost to (max: $Duskmana, 10))` to drain him.
  Your shield spell, Vylin's firebolts, and Kin'eer's blue flame and prayers cost MP too: `(set: $Vylinmana to (max: 0, it - 3))`.
  Resting restores MP; the Merchant sells a mana potion. From Party stats, Dusk can turn his MP into HP for you or the party while he has any left.
- `$Larminjured`, `$Rarminjured`, `$Lleginjured`, `$Rleginjured` use **0** = fine, **1** = injured, **2** = badly injured.
  Resting (the `Rest recovery` passage, run when you leave camp) heals 1s but not 2s. A full heal from Dusk sets the limb back to 0.

## Story variables added for Chapter 1
- `$Gold`: the party's money (starts at 10). Shown in Party stats; spent and earned at the Merchant.
- `$Poisoned`: 1 while the player is poisoned (the hallway cut). The `header` passage `Poison` takes 1 HP per passage (never below 1) until someone cures it.
- `$Route`: `"lock"` if Dawn picked the front door (mercenaries inside), `"break"` if Kin'eer broke it (guards). Shared passages use it to say "guards" or "mercenaries".
- `$Metvoid`: 1 once the party has seen one of the creatures (or its body), so later passages can say "another one" instead of describing a first sighting.
- `$Trapknown`: 1 once the party knows the door past the first room is trapped.
- `$Vylinsling`: 1 on the route where Vylin's arm is in a sling.
- `$Secretfound`: 1 once the party knows about the secret passage, so the explosion scenes don't "discover" it twice. (With `$Metvoid`, they also say *how* it was found.)
- `$Room3way`: how the player reached Room 3 (`chased`, `passage`, `stairs`, `roped`, `dropped`, `rescue`, `fell`, `split-below`, `split-above`); Room 3's text depends on it.
- `$Fallen`, `$Abovegroup`, `$Alone`: who fell through the false floor, who was with you when you fell, and whether you went on to the Merchant alone.
- `$Loopnumber`: which life the player is on (1 until they die). It only goes up when the player picks "Go back" in `Death`, so visiting `Adventure start` from "Reminisce on your party" doesn't count. Use `(if: $Loopnumber is 1)[...](else:)[...]` for text that should change once the player has died.
- `$Scars`: things that happened in earlier lives (see "Replays" below). Never reset.
- `$Chapter1done`: 1 once the player has beaten the lantern with the sunstone. It is never reset, and `Adventure start` shows a "You have completed Chapter 1!" note while it's set.
- `$Leftvylin`: 1 if the player walked away while Vylin was badly hurt ("Go check the next room"); leads to the empty-shop scene after the Merchant.
- `$Shopseen`: whether the Merchant's introduction has played this life.
- `$Helpmethod`, `$Pouch`: how you went down after whoever fell in Room 2, and whether you grabbed the pouch at the metal door.
- `$Lorelantern`, `$Ending`: whether you heard the merchant's lantern story, and which ending of Chapter 1 you chose.
- Items the Merchant sells (`Healing potion`, `Splint kit`, `Sunstone`) are in `$Items`; potions and splints are used from Party stats.

## Music
The background music is started by the Story JavaScript (Story → Details → JavaScript in Twine), not by a passage.
It loops for the whole story, never restarts when you change passages, and resumes where it left off after a page reload.
Browsers don't allow sound until the player clicks or presses a key, so it begins on the first click.
The **Mute** button silences it without stopping it, and the choice is remembered on that browser.

## Writing for more than one path
Many passages can be reached from different routes. Before mentioning something that only happens on some routes, wrap it in a check on the variables above, e.g. `(if: $Route is "break")[guards](else:)[mercenaries]`.

## Replays (the time loop)
On the first life the lantern always wins: every choice in the observatory ends in `Death`.
`$Scars` is a list that is never reset by dying. Passages add a word to it when something happens there
(e.g. `boom` at the trapped door, `helpfight` when dying in "Help in the fight", `lantern` at the lantern).
On later lives, small instinctive nudges appear only where the player has been hurt before: a hand that stops on the
trapped door's handle (`boom`), a glance up that spots a creature first (`passage`), legs that won't carry you into a
fight you died in (`helpfight`). Some of these open new choices that change the route. To add one:
`(set: $Scars to it + (a: "word"))` where it happens, and `(if: $Scars contains "word")[...]` where the nudge goes.
Once the player has died at the lantern, "Look closer at the flame" hints that light hurts it; if they have the Merchant's sunstone
(it's used up if they light the gallery with it), "Hold the sunstone up to the lantern" wins, shows the End of Chapter 1 screen,
and starts a new life without going through `Death`.
When writing replay-only text, keep it to feelings and instincts. The player character should never clearly remember dying.

## Fights
Fights use two shared passages: `Fight` / `Fight: turn` (tower background) and `Fight in the passage` / `Fight in the passage: turn`
(secret-passage background). They work like a tabletop round: each turn the player picks one move, a d20 roll decides how it goes,
then the enemy answers.

- **Attack**: roll + 2 against the enemy's defence (`def`); a 19–20 is a critical hit for double damage. Sometimes the enemy is faster and hits first, spoiling your swing.
- **One huge swing**: big damage, more likely to whiff, and you take extra damage that round.
- **Shield bash**: small damage, but if it lands the enemy's attack misses.
- **Raise your shield and hold**: halves the hit; a good roll blocks it completely and gets a quick cut in.
- **Shield spell** (4 MP): blocks the hit completely.
- **Draw it in for Kin'eer / Make an opening for Dawn**: set up a big hit from a party member.
- **Call on Dusk's magic** (6 MP, through `Dusk casts`): big damage, especially against creatures hurt by light.
- **A one-time move unique to each fight** (`env`): e.g. driving the creature into Dusk's runes, toppling the weapon rack.
- **The sunstone** (lantern only) and **running** where the fight allows it.

Every round one other party member also attacks. In dark fights (`dark`), Alkin and Vylin can barely see and mostly swing blind from behind
Kin'eer and Dawn. The enemy sometimes turns on a party member instead of you. Text changes when the enemy, you, or a party member is badly hurt.

Fight text names the enemy instead of saying "it" (each enemy has `one`/`One`, e.g. "the creature", used mid-sentence).
Lines are picked by the `Say one` passage: put the options in `$Opts` and `(display: "Say one")`. It remembers the last 16 lines
shown (`$Recent`) and avoids repeating them, so the same line rarely shows up twice in a row. You can use it anywhere, not just in fights.

To start a new fight, set `$Foe` and `$Foehp` and `(go-to: "Fight")`. Copy one of the existing setups (in `Attack the creature`,
`Room 2: The real door`, `The gallery`, `The lantern awakens`, or the camp ambush in `Protect Dusk`) and change the text and numbers.
Key fields: `name`, `one`/`One`, `hp`, `def`, `power` (its hits do power-2 to power), `steel` (`full`, `half`, or `none` damage from weapons), `light`,
`dark`, `env`/`envmin`/`envmax`/`envdesc` (its unique move), `win` and `flee` (passages to go to), and lists of lines (`prompts`,
`lowprompts`, `hits`, `strikes`, `dusk`). The Rune-etched sword from the Room 2 armory adds 2 damage to sword attacks.
