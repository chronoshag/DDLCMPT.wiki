**This guide is here to give you a more detailed run-down of what the MPT does and why it does it like it does it.  This is a fairly dense read; if you're just looking for how to use it without getting too far into the weeds, [click here to return to the basic guide.](https://github.com/chronoshag/DDLCMPT/wiki/Basic-User-Guide)**

So, the idea behind the MPT is twofold:

1. Being able to have a very robust/versatile posing tag system that allows for quick and intuitive tagging of poses, without slowing the user down beyond the initial learning curve.
2. Being able to quickly change between moods and expressions without too much concern for what exact pose or expression you need to go to for most tasks, but leaving the ability to specify a particular expression at any time for when you need the exact right expression for that important emotional moment.

So, with that in mind, this section will primarily go over how to use it in your project, without delving into the programming and logic details too heavily and just using the base logic (Refer to Section 4 if you’re interested in learning more about that).

If you’re using this, it’s likely that you’re coming from using one of two different main types of posing styles - either the base game’s poses (“show sayori 1a at t11”), or possibly also AgentGold’s posing tool (“show monika u122111 at t11”).  This is a massive oversimplification, but the important thing to note is that in both of those cases, you’re fundamentally doing this:

1. Indicating which character you’re referring to (Either with “show [CHARACTER] [tag]” or in-line with a line of text from the character like “[CHARACTER ABBREVIATION] [tag] “[dialogue]” “).
2. Indicating which pose/expression they’re showing (“show monika [TAG]” or “m [TAG] “dialogue”), by exactly typing in a specific tag.

This tool doesn’t change anything about the first part of that - you’re still doing “show monika” or “m [dialogue]” the whole time with this.  What’s different is the second part of that - the tags.

If you’re using the base posing system, then you’re basically restricted to the relatively small set of premade expressions for the game, and/or have expanded upon them with more premade expressions...and have to go make a new definition every time you need a new expression to use, which ultimately results in a single tag again.  You also have to do this with the arbitrary set of pose tags that are completely undescriptive and not particularly intuitive, meaning you have to either memorize an entirely different list for each character...or you have to have a cheatsheet out constantly due to said lack of description.

If you’re using AgentGold’s posing tool, you have a lot more versatility, which is good...at the expense of having to learn and memorize an even less intuitive tagging system.  Further, to generate the poses you want to use, you then have to separately run a perl script to scan all your files, see what tags you’ve used, and then generate the definitions for you in a separate file.  This isn’t too big of a problem if you don’t do this often, but if you need to check on poses or tweaks often enough, it starts to become slower and slower to have to repeatedly remake the files just to see what the poses actually look like.  If you need to see *one* new expression, you need to run through the script...and then if it turns out that it wasn’t right and you need to tweak it, you then need to run it *again*...and as many times as you need to, until you have the right expression in place.  This is known as “a huge time sink”.

With the MPT, all of these cons are accounted for:

* All the tags have relatively straightforward and intuitive names, which are easy to comprehend and remember without having to resort to rote memorization.
* There are also intentionally short tags that you can use as well, if you’re okay with learning shortened tag names to speed along typing/inputting your poses.
* Since they’re built with a feature that’s native to renpy - layeredimage, which is specifically designed to bypass having to create individual definitions for *each* image you wish to use - there is no need to either hand make a new definition or run an external program to do it for you; it just works on the fly, no further coding necessary.

So, how do you use this?  Well, here’s the big thing to remember - you’re going from one single tag to a multiple part tag that tells renpy what to show on the character.  So, instead of either:

“show yuri 1a at t11”

Or 

“show natsuki u213114 at t11”

You’re instead doing something like this:

“show sayori turned rup lup happ om e2a awkw at t11”

So, I just went on a tangent saying how much quicker this MPT thing is, and then threw that really long series of tags at you - what gives, right?  I thought this thing was supposed to be quicker and easier!  Well, it still is, for a lot of reasons -  and to really demonstrate the strength of this thing, let’s take a base pose from DDLC and look at how we could show it.  One important thing to keep in mind is that the idea behind the MPT is that it’s intended to work around how posing is really done - which is less to do with how quickly one specific image is brought up on screen, and more to do with how quickly you are able to switch and flow between multiple images over the course of your script.  This is where the advantages of the MPT really become obvious.

For this first example, we’ll take a base pose that’s available in DDLC and replicate it when possible in both the posetool and the MPT - and in the interests of being fair, this particular expression happens to have a mood tag that covers a lot of the required things going on.  Anyway, here’s what we’re comparing - we’re going to assume that sayori isn’t anywhere on screen yet, and thus have to freshly introduce the character to the screen.  This way, the older systems have as much of a chance as possible:


Base DDLC:
“show sayori 3l”
Posetool:
“show sayori u212222”
(Make sure to run the perl script after putting the tag in your script.)
layeredimage:
“show sayori turned lup nerv om e1b awkw”


So far, it’s not looking all that great for the layeredimage system - that’s a whole lotta tags for this particular premade pose, though I’d still argue that every tag for the MPT is more intuitive than either of the old systems.  Here’s a quick breakdown of those tags, for the record:

* “turned” is the overall pose for Sayori; it basically denotes that it’s this ¾ view that is her “normal” pose in the game, and not an alternate pose like her “finger tapping” pose.
* “nerv” is the mood in use for this pose.  This is important, but we’ll come back to what it’s actually doing later.  For now, just keep in mind that this tag is present on her.
* “lup” means “left arm up” - or, rather, her right arm, since that’s her right arm but it’s the left arm that we see on screen.
* “om” means that her mouth is open.  This is an automatic tag - we’ll get to what that means later.
* “e1b” is that specific set of eyes - “large pupils, looking to her right”.  This is a specific tag, which means that only those eyes will ever be shown while the tag is in effect.
* “awkw” is her nose area - it’s the “awkward sweat drop” there.

Now that the character’s been shown on screen, this is where the real strength of the MPT and moods come into play.  Our hypothetical script now has Sayori on screen, and now she’s going to be changing pose a bit as she talks and emotes through the script.  First, lets have her drop her arm down:


Base DDLC:
“show sayori 1l”
Posetool:
“show sayori u112222”
(Make sure to run the perl script after putting the tag in your script.)
layeredimage:
“show sayori ldown”


Aha - here’s where we see our first big change with the MPT: notice that all we said here was “ldown” - to put the arm down, and nothing else.  Because of how the MPT splits the tags of the images apart, it’s able to take changes to one part of the sprite, and retain the changes to the other parts; for both of the previous systems (and especially the pose tool) every tag you give them must include every part of the pose, even if all you want to change is one part of it.  This doesn’t seem that bad with the base DDLC poses yet, since all we’ve done is changed an arm, but for the pose tool this means a lot of either copy/pasting or hoping you correctly put the entire pose back in exactly the same except for the one thing you want to show differently - which, again, isn’t helped by how much less intuitive the tagging system is for the pose tool (We’ll talk about that specific problem a bit more later).  Anyway, in our hypothetical scene, sayori now wants to close her mouth with a smile, but (again) change nothing else:


Base DDLC:
This image doesn’t exist in base DDLC.  Time to open up your art editing program of choice, edit a new version of the sprite, and then write a new definition!  That, or just be satisfied with “1y,” since that’s the closest pose to this one, but changes the sweat drop for a blush too.
Posetool:
“show sayori u111222”
(Make sure to run the perl script after putting the tag in your script.)
layeredimage:
“show sayori cm”


This is the point at which the base DDLC poses immediately fall apart, and either the pose tool or the MPT becomes the obvious winner.  It’s the usual thing for the posetool - either remember that the third numeral needs to be “1” for this specific closed smiling mouth, or look it up on a cheat sheet of some sort if you’ve forgotten (In fairness, you’ll probably need a cheatsheet for the MPT too, but we’ll soon show why it’s nowhere near as big a hassle as with the Posetool).  Now, our script needs Sayori to close her eyes for some reason - and, while she’s doing so, she starts to blush too:


Base DDLC:
This image doesn’t exist in base DDLC.  Another round of image editing and making a new definition!
Posetool:
“show sayori u111392”
(Make sure to run the perl script after putting the tag in your script.)
layeredimage:
“show sayori ce blaw”


So, with the MPT, we’re starting to get the idea here - we can close the eyes with “ce” and we can close the mouth with “cm”.  How do we open them back up?  Simple - with “oe” and “om”:


Base DDLC:
This image doesn’t exist in base DDLC.  Another round of image editing and making a new definition!
Posetool:
“show sayori u112322”
(Make sure to run the perl script after putting the tag in your script.)
layeredimage:
“show sayori om oe”
(To be fair, these are no longer the same eyes as from before, but that’s because these eyes are the actual automatic eyes for this mood.  If you wanted to keep using the same open eyes as from before, you would continue to use “e1b”.)


Okay, that’s pretty simple, but you might already be thinking of a problem with this - those “oe”, “om”, “ce”, and “cm” tags are pretty short and easy to remember, but those specific mouths and eyes are what they show?  What if I want a different mouth or eyes or something - those are obviously going to be something weird and less intuitive because those tags are already taken up, right?

Nope!  This is where the huge advantage of this system’s “moods” comes into play - remember when we first showed this image, we showed Sayori with the mood tag “nerv”?  That stands for the mood “nervous” - and every mood in this package has defaults that change what automatic tags do for that specific mood.  Remember how the tags being applied to the character only change when we tell them to?  Well, if we change the mood, it changes what the definitions for any automatic tags present are.  Lets see that in action.

Our script now needs her to have a neutral expression on her face, but she’s still blushing.  We’re not going to add or remove any tags other than her mood for this next example, but keep in mind that she still has the automatic tags “om” and “oe” applied to her right now:


Base DDLC:
This image doesn’t exist in base DDLC.  Another round of image editing and making a new definition!  Once again, there’s an expression that almost is the same - 1c - but it doesn’t have a blush on it.
Posetool:
This one’s not quite applicable, since this mouth does not exist in the posetool, but in fairness it’s not too difficult to add an asset to either it or the MPT.  It’s the same format as usual, though:
“show sayori u11#311”
(Make sure to run the perl script after putting the tag in your script.)
layeredimage:
“show sayori neut”


Since Sayori’s mood has changed, the definitions for what “oe” and “om” are have changed too - as well as the definitions for “cm”, “ce”, and “brow” (did you notice her eyebrows change?  That’s part of the mood, too!).  So no matter what mood you have displayed the automatic tags “om,” “cm,” “oe,” “ce,” and “brow” will always show the appropriate version of the open/closed mouth/eyes and eyebrows if you tell it to do so.  In fact, it goes even further than that, in that all poses and moods have defaults even if you don’t give them anything at all for a particular part of the image.

We’re going to pretend that we start fresh with Sayori here to demonstrate this - we’ve either used the function that refreshes a character’s tags (Which intentionally drops everything but the pose tag off the character - more on that later), or we’ve done something like hidden Sayori and then have shown her on-screen again.  Here’s the bare minimum to show a sprite with MPT:


Base DDLC:
This image doesn’t exist in base DDLC.  Another round of image editing and making a new definition!  1b is the closest you get, but the mouth is different.
Posetool:
“show sayori u11a111”
(Make sure to run the perl script after putting the tag in your script.)
layeredimage:
“show sayori turned”


If you forget to put something for any single spot into either of the other two tags’ systems, then you won’t show anything at all (unless you’re in the SDK, in which case you’ll see the placeholder “missing image” sprite that lets you know you screwed up).  The MPT, however, intentionally has defaults for each tag in a pose, so that if you don’t want or need to specify a tag, you’re covered; the only thing you’re required to give it is the pose tag specifically when you first show the character.  That’s what “turned” means here - for Sayori (and Natsuki and Yuri), “turned” are their standard body positions in the MPT, while Monika’s standard is instead “forward”.

Basically, every time a sprite in the MPT is shown, everything that’s required for the character - the mood, the outfit, the arms, the mouth, the nose (blush), the eyes, and the eyebrows - either has an explicit tag given to it by the user, or it doesn’t see one given to it and thus shows the default for that; there’s no “Whoops, I forgot to put that part in, so everything has broken.”  The whole point of the system is to make it quicker and easier for you - the user - to just get on with the job of posing everything you want, and skimming over whatever isn’t important to you as you go along to save time.

All of the following attributes have defaults on each character if the sprite doesn’t currently have a tag defining it:

* The character’s outfit (Defaults to “uniform”.)
* The character’s mood (Defaults to “neut” for “neutral”.)
* The character’s arms (Default to “rdown” and “ldown” for their respective arms.)
* The character’s mouth (Defaults to “cm”, for “closed mouth”, which is an automatic tag that changes based on mood.)
* The character’s nose/blush (Defaults to “nobl”, for “no blush”, which intentionally does not change based on mood.)
* The character’s eyes (Defaults to “oe”, for “open eyes”, which is an automatic tag that changes based on mood.)
* The character’s eyebrows (Defaults to “brow”, which is an automatic tag that changes based on mood.)

Each of these attributes can only have one tag in place at a time - if a sprite is passed a tag for an attribute that it already possesses, then the new tag overwrites the old tag.  There’s no worry about tags somehow clashing with each other like this, or needing to remember what tags are already shown on the character if you don’t want to (The one exception being if you make the mistake of passing two tags for the same attribute to a sprite on the same line; this will throw an error in renpy.).

In addition to the defaults tied to moods, every attribute has separate tags for when you don’t want to use the default - like when you need a very specific face for something, but there isn’t an existing mood that works exactly for what you need.  Let's say you have shown Sayori with a particular mood - she needs to be shocked at something, so you show her as such (We’re assuming that she hasn’t been shown on screen before, so we’re once again starting with the pose tag):


Base DDLC:
This image doesn’t exist in base DDLC.  Another round of image editing and making a new definition!
Posetool:
This one’s not quite applicable, since these eyes do not exist in the posetool, but in fairness it’s not too difficult to add an asset to either it or the MPT.  It’s the same format as usual, though:
“show sayori u11####”
(Make sure to run the perl script after putting the tag in your script.)
layeredimage:
“show sayori turned shoc”


Okay, good - but, on the next line, you need her to be happy at the thing she’s shocked by, but still a bit surprised.  The “shocked” mood’s open mouth isn’t really right for your use:


Base DDLC:
This image doesn’t exist in base DDLC.  Another round of image editing and making a new definition!
Posetool:
This one’s not quite applicable, since these eyes do not exist in the posetool, but in fairness it’s not too difficult to add an asset to either it or the MPT.  It’s the same format as usual, though:
“show sayori u11####”
(Make sure to run the perl script after putting the tag in your script.)
layeredimage:
“show sayori om”


This is where being able to specify a particular component comes into play; you need her to have an open happy mouth as she talks about whatever’s going on - also, you decide that she should really have the awkward sweat drop too, so lets add that in too:


Base DDLC:
This image doesn’t exist in base DDLC.  Another round of image editing and making a new definition!
Posetool:
This one’s not quite applicable, since these eyes do not exist in the posetool, but in fairness it’s not too difficult to add an asset to either it or the MPT.  It’s the same format as usual, though:
“show sayori u11####”
(Make sure to run the perl script after putting the tag in your script.)
layeredimage:
“show sayori mb awkw”


“mb” is not a default, it’s that specific open mouth - no matter what mood is in play, passing “mb” to Sayori will get that mouth, and no other one.  Every component of the face has this same system - you can always decide on a specific mouth/nose/eye/eyebrow graphic, no matter what else is going on with your image.  (The sole exception being certain eyebrows have issues with certain Yuri eyes, and thus are coded in not to display with those eyes.)

Now, the next line for Sayori just happens to have a whole lot going on.  You eventually decide to do the following:


Base DDLC:
This image doesn’t exist in base DDLC.  Another round of image editing and making a new definition!
Posetool:
It’s the same format as usual:
“show sayori u12####”
(Make sure to run the perl script after putting the tag in your script.)
layeredimage:
“show sayori rup -awkw -mb cry oe”


There’s a lot to unpack here.  Let's go through this one thing at a time:

First off - take a look at the order I gave those tags to Sayori.  It’s...pretty strange, isn’t it?  Can you work why they’re in that order, and what the logic is behind it?

The answer is that there isn’t any!  The MPT doesn’t care in the slightest about the order of attribute tags for a pose - each of these statements would result in exactly the same image as the picture above, and are all equally valid:

“show sayori rup -awkw -mb cry oe”
“show sayori -mb cry -awkw oe rup”
“show sayori cry rup -mb oe -awkw”
“show sayori rup cry -awkw oe -mb”
“show sayori oe -mb rup -awkw cry”
(etc, etc)

This is another huge advantage the MPT has over the pose tool in terms of speed and usability; the pose tool requires both that you feed it a value for each and every spot in the tag - which is particularly draining when you’re typing out the same tag over and over except for one change in the tag - as well as also requiring that you get the order right each and every time.  If you accidentally transpose two of the numbers without realizing it, you will end up with a tag that looks like a normal, “correct” tag at a glance - and, worse, remember that you won’t realize this mistake until after you’ve run the perl script and taken a look at it in action!  Guess who’s fixing the problem and running the script again to check that it’s been fixed...

The MPT, however, just doesn’t care - throw the tags in whatever order you think of them!  It’s all fine.

There is one possible exception to this, though as of this writing the exact cause is still being determined.  The leading theory is that this is an issue present in earlier versions of Renpy 7.x, but does not seem to apply when using the current (as of this writing) version of Renpy, 7.3.5.  Test this caveat yourself, and if the following doesn’t seem to apply to you, then you can safely ignore it:

The only known exception to the tag not mattering is when you need to show a character in a particular pose - such as when they first come on screen with a new “show” statement.  It’s possible that Renpy will misinterpret that tag as an attribute, and not assign it as a pose correctly; this will result in your sprite incorrectly displaying.  In that case, the only thing you need to make sure you get the order right for is that the pose itself needs to be the first thing in the list:

“show sayori turned om ce happ b1a” is a valid image.
“show sayori om ce happ turned b1a” is not a valid image, and will display the “missing graphic” sprite (or not show anything in a finalized build) if you try it.

The next thing - notice some of the tags have a hyphen in front of them?  Specifically “-awkw” and “-mb”?  The hyphen there basically means “remove this tag from the sprite” - so there is no longer the “mb” or “awkw” tags applied to the sprite.  As a result, both of those attributes - the mouth and the nose/blush - return to their defaults like normal.  The mouth specifically defaults to the open mouth for her “cry” mood, which is that large open mouth like you see there, while the nose/blush defaults to just her normal skin tone.

Finally, notice that I also passed it the “oe” tag...except that her eyes were already open.  If you ever pass a tag that happens to be exactly the same as a default that’s already there...then, well, it’s okay!  It won’t somehow break something, so you don’t have to worry about if you give it “too many tags” or something like that, so long as you always follow the rule not to give two tags for the same attribute at the same time.

Before you ask, giving two tags only applies if you’re giving it the same tags that are supposed to stay on the character - if you’re removing a tag for an attribute, that doesn’t count.  So, if you decided to now close her eyes like so:

“show sayori -oe ce”

...Renpy won’t have any problem actually doing that for you.  It’s not necessary to type that since simply giving it the “ce” tag will automatically overwrite the existing “oe” tag, but it won’t break anything to do so.

Okay, so!  I know that was a lot to get through, but now that you’ve gotten through it, you have 95% of the knowledge needed to work with the system and just be off and running!  The other subsections here go into a bit more minute detail about how things work and interact with each other.  Feel free to skip them for the moment - you can come back and read them later.
2B - Refreshing a Sprite:
If you’re anything like me and how I use the MPT, you’ll be throwing tags at sprites left and right to do this thing or that thing constantly with characters and their expressions (I do this so often, in fact, that it’s what led me to literally make an entirely new posing system in the first place…).  Sometimes, though, I want to just return most (or all) tags on a sprite to their defaults and start from fresh with the tags that are being applied to the sprite.  This isn’t strictly necessary to do - since you can always just overwrite a tag for an attribute with an appropriate tag instead - but if you want to drop all tags off a sprite and return to all the default values for it with a relatively short command, there’s a series of functions designed specifically for that:

“$ mref()” will drop all tags off Monika’s sprite, if it’s both on-screen and actually using an MPT pose.
“$ sref()” will do the same for Sayori.
“$ nref()” will do the same for Natsuki.
“$ yref()” will do the same for Yuri.

If you use any of these lines in your script, then it will return the sprite to all default attributes for whatever pose it is in at the time; this effectively removes all tags (other than their pose) from the sprite, which results in the sprite assuming all defaults.  Without getting into it too much...this is basically what’s happening:

You’re showing a sprite with any number of tags currently applied to them.  Example: Yuri is shown on screen, and is currently:
“yuri turned angr b2a om ce rup lup awkw”
You invoke her refresh function:
“$ yref()”
After the line that the function runs on, Yuri now has the following tags applied:
“yuri turned”
Because there are no longer tags explicitly in place for any of her attributes, they all default to their default values, even if they’re not being shown.  In this specific instance, it’s the equivalent of if you had decided to explicitly show Yuri as:
“yuri turned neut ldown rdown cm nobl oe brow”

From this point, you could immediately throw new tags onto her if you desired.  Literally the next line after “$ yref()” could then be “show yuri happ om”, and the end result would be an instant and seamless transition from the first sprite shown (“yuri turned angr b2a om ce rup lup awkw”) to the new sprite shown (“yuri happ om”).

Note that the refresh functions will reset their clothing back to “uniform” - so if you’re using a casual outfit, you’ll need to put it back on them after invoking the command.  (Later updates may account for this and allow the function to leave that attribute alone.)

One final note: If you hide an MPT sprite at any time, all tags are dropped off it; they will not persist and show up again the next time you show the sprite.
