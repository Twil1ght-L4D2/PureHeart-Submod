# Pure Heart 1.21

Zero-tolerance NSFW filter for Monika After Story. Removes the revealing outfits and the risque topics, and keeps hugs, kisses and everything wholesome untouched.

## Fixes in this version

### Gifts

- **Gift-to-outfit mapping works again.** The table that links a gift file to its outfit was built too early, before MAS loaded its gift names and spritepacks. It is now built after MAS finishes that step, so a banned outfit gift is caught even when the file name looks harmless.
- **Gift checks use the online lists.** Refusing a gift used the built-in lists only. It now uses the active lists, including anything downloaded online. The built-in lists are only a fallback.

### Christmas and holiday outfits

- **Christmas Eve event locked.** The event that puts Monika in the Christmas lingerie on the night before Christmas is now locked. It was missing from the lock list. Because the filter removes the lingerie from the wardrobe, MAS thought she had never worn it and played the scene again.
- **Outfits cannot be forced on anymore.** MAS sometimes puts an outfit on Monika directly, without going through the wardrobe. The filter now catches those calls and swaps a banned outfit for a safe one (for example `santa_lingerie` becomes `santa`). A banned outfit also can no longer be unlocked in the wardrobe by an event.
- **Built-in safety lists always apply.** Online lists can add entries, but they can no longer remove the built-in locked events, greetings or replacements. This also covers the Christmas Eve event, even if the online list does not mention it yet.
- **New Year's check.** The New Year dress event was already locked and its dress was already blocked. The new outfit guard adds a second layer in case anything else tries to put it on. No change was needed for New Year.

### Online list update

- **Approved outfits work without a restart.** When a new list allows an outfit that had been removed, it now comes back into the wardrobe right away, with its previous unlocked state. Before, it only came back on the next launch.
- **Version comparison fixed.** Versions are compared as numbers instead of decimals, so `1.10` now counts as newer than `1.9`. Zero versions like `0.0` are rejected. The submod version is defined in one file only.
- **Cache version updated after an automatic check.** Applying a list found in the background now updates the stored cache version, as the manual check already did.
- **Missing fields from an online list fall back safely.** If a list arrives without `events`, `greetings` or `replace`, or with them empty, the built-in ones are used.
- **Wardrobe replacement fixed.** When a replacement outfit is missing, the filter now falls back to the real default uniform.

## Check these in game

1. Start the game and open `game/Submods/PureHeart-Submod/ph_gifts_debug.txt`. The line `gift map built, N sprite gifts known` must show `N` greater than 0.
2. Give a gift file for a banned outfit. Monika must decline it with the polite message, and no banned outfit must appear.
3. Run Talk > More > Twilight > Check the list for updates. If an outfit was newly approved, it must be in the wardrobe in the same session.
4. If Monika is wearing a banned outfit when you launch the game, she must change into a safe one.
5. On December 24 evening and December 25, Monika must not wear the Christmas lingerie or play the Christmas Eve lingerie scene. She can still wear her normal Santa outfit.
6. On December 31 and January 1, Monika must not wear the New Year dress.

Note for the list maintainer: `mas_d25_monika_christmas_eve` still needs to be added to the `events` list in the PureHeart-Lists repository. The submod already blocks it from its built-in list.

## Install

1. Download `PureHeart-Submod-1.21.zip` below.
2. Extract it into your MAS `game/Submods/` folder.
3. Start the game. Monika thanks you the first time.

SHA256: `cee01e15b7b820ba4b2e9ad26ca19bfe63e26c6c052bc066d7ea68a0037d66ee`
