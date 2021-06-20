Once you've upgraded your SDK to use Renpy 7 and have added in the MPT files to your project, you're now able to start posing and using characters with the MPT!

**If you'd like a more detailed breakdown of how and why the MPT works like how it does, please read the guide located [here](https://github.com/chronoshag/DDLCMPT/wiki/In-Depth-MPT-Introduction).  Be warned, however, that it's a rather lengthy read.  If you're just here to learn how to use the tool directly, then keep reading below.**

First off, it's important to note that if you're new to how `layeredimage` works, then you'll eventually want to read up on it at some point over on the Renpy documentation; for the moment the most important thing to note is that `layeredimage`s all use text tags called "attributes," and the actual sprite on-screen has one long string that lists all the attributes that exist currently on that sprite.  When you're showing a `layeredimage` sprite and changing how it appears, what you're really doing is adding or subtracting attribute tags to this string to make those changes.  The rest of this guide will likely use the terms "attribute" and "tag" interchangeably, but the official name is "attribute" so far as Renpy's concerned.

All characters are slightly different from one another with how their tags work, but they largely follow the same format for how to call poses with them; major differences that are important to note will be pointed out.

All characters have a "main" pose that you must specify - this is as follows for each character:

- Sayori, Natsuki, and Yuri all have `turned` as their "normal" pose.
- Monika has `forward` for her "normal" pose.
- Each character also has a pose unique to themselves: `lean` for Monika, `tap` for Sayori, `cross` for Natsuki, and `shy` for Yuri.

So at the minimum, you must show a character with their name and the pose you've chosen for them.

Beyond that is where the customization and automation of the MPT comes into play; there are attributes for at least the following in each of the character's "normal" poses.  These are known internally in the code as "groups", which are basically allowed groupings of attributes that may show up in the string for the sprite.  **Only one of each of these tags may appear in the string for the sprite,** otherwise Renpy itself will produce an exception:

- Their outfit
- Their left and/or right arms
- Their mouths
- Their blush
- Their eyes
- Their eyebrows
- And, the reason behind the name of the MPT, their moods

Whenever you show a character in a pose Renpy is looking through the string to see what attributes have been given values - but it's important to note that you do not *have* to give values for each attribute; The MPT will intentionally substitute with a default for any given attribute if it does not find a tag explicitly given for it in the string.

This way you can save time by ignoring any attributes you don't want (or care) to give values for since the system will substitute with a default in this situation.  If you want to be very specific with your posing, though, then you can specify as many of these tags as you want, and the character will be shown with those attributes exactly as you've specified them.

All of the groups for the tags should be fairly self-explanatory, but the one that needs the real explanation is the "mood" group.  This is the primary way that the MPT's designed to save time and effort for whoever is posing the sprite.

The defaults for the mouth/eyes/eyebrows intentionally change depending on what mood is given to the sprite; e.g. if you give the `sad` tag to a sprite, then all those features change without you having to specify them individually.  You can still give specific tags for them, however, and whatever you specify for those attributes will overwrite whatever the default would be for that tag, allowing you to continue to mix and match tags as you see fit.

To fit in with this - as well as make it quicker and easier to show certain things that would happen regularly with characters as they emote and converse - two of the groups, `eyes` and `mouth` each have two tags that are designed to have a default that changes with each mood, and the `brow` group also has its' own default tag as well.

- To show the "open" mouth for any mood, use the tag `om`
- To show the "closed" mouth for any mood, use the tag `cm`
- To show the "open" eyes for any mood, use the tag `oe`
- To show the "closed" eyes for any mood, use the tag `ce`
- To show the default brow for any mood, use the tag `brow`

This is done to try and streamline posing in dialogue as much as possible; this makes it so that you can just give a sprite a mood tag, and then use `om` to open their mouth as they are talking and `cm` to close it once they're done, without having to specifically remember what each *specific* mouth would need to be, you just have to remember the tag for the mood and `om`/`cm`.  The same obviously goes for `oe`/`ce`/`brow`, so that you'll quickly and easily be able to get appropriate versions of those attributes.

[Insert examples.]