## "Packing failed: file in use"
You don't want to have any of the final spritesheets open or being used when you pack. I mostly encounter this issue if I opened up a spritesheet with my photos app. Just close your image and try again. (I've found you can actually close it a second or two after trying to pack and the program can still handle it).

## "Some duplicate sprites are not modified"
This means that you have sprites which meet at least one of the following conditions:
* At least one "group of duplicates" (a set of frames which are identical in the vanilla game) is still unmodified from the vanilla game.
* At least one "group of duplicates" has mismatched sprites - generally, you want all sprites in a group of duplicates to be identical.

## My program crashed and no longer opens/has stopped working.

Navigate to your user folder, then "Customknight Creator". Delete "savestate.json". This is not a big deal; you will just have to show the program where your root folders are and where to output again. This should fix most or all problems you have with the program breaking or not opening.

## One of the sprites in my running animation is "off" and it doesn't loop properly!
It's not in the sprites themselves, but for some reason in the code, Team Cherry has replaced 005-09-009 (the tenth frame of run) with 006-05-156 (the 6^th^ frame of slash). Make sure that all major factors-especially the head-match between this frame of slash and your run animations.

## "My coloring or lighting looks off!"
Make sure the brightness in the game is set to 100%. The lighting engine also adds effects on top of the knight depending on where you are, so it might look different.

## Other issues
Open an issue on this GitHub, or DM me (cmot#0398) or Maverick (Maverick#2345) on Discord.