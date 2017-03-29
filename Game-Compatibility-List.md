This page documents the games that I or others have tested with ModelMod.  

Note, even if a game is listed as "working" here, that doesn't mean you should use ModelMod with it.  See the [Disclaimer](https://github.com/jmquigs/ModelMod/blob/master/Docs/userguide/README.md#caution--disclaimer).

## Working Games

* Dragon Age 2
   * Works, some models not supported due to use of vertex stream 1 (or higher)
   * Legality assessment: unknown, but this is an old game, so it may not matter as far as the developer is concerned.  Use of game requires login to an EA account, so its possible your account could be banned for using this program.  
* Guild Wars 1
   * Works, but only for characters, because you need to make inventory swaps to force GPU rendering.  You can use [Guild Wars Dress Up](http://argos-soft.net/Archive/GwDressUp/) to experiment with models.  For instance, to snap Mesmer armor you should use "Canthan" gloves, and use any body/leg/foot armor other than canthan.  Complete matching armor sets will usually use CPU rendering, which is not supported.
   * Legality assessment: this is an older MMO, and the developer was tolerant of a similar program (TexMod) and made some public statements to that effect.  But can't be sure what they think about this program.
   * Without a public a statement of tolerance from the developer, you risk your account being banned by using this program.


* Guild Wars 2
   * Works generally.  Has performance issues in intense scenes (WvW, Tarir).  May crash the game after a few hours.
   * You must use the 32-bit version of GW2.  In the ModelMod launcher, after creating a profile for GW2, 
   select "Game Profile..." and enter "-32" in the command line arguments.  Also make sure "Reverse game normals"
   is checked (otherwise your your models will have funky lighting problems while in-game).
   * Legality assessment: I suspect the user agreement prohibits this kind of program, specifically [Section 8](https://www.guildwars2.com/en/legal/guild-wars-2-user-agreement/).  The program 
_may_ be acceptable when compared with the ["official statement on mods"](https://forum-en.guildwars2.com/forum/support/support/Policy-3rd-Party-Programs-Multi-Boxing-Macros/first#post354869).  
   * Without a public a statement of tolerance from the developer, you risk your account being banned by using this program.

* Skyrim
   * Works.  Some models have differing z-origins which cause them to not appear in preview window.
   * Legality assessment: Unknown.  However, the developer directly supports modding of this game.  I would 
   guess that the developer will not take action to block it.

## Non working Games

* Mass Effect 1&2: CLR initialization failure.  May work once I integrate the CoreCLR, no timelime on that though.
* Mass Effect 3: Injection failure.  Could be obfuscated or using DRM.
* Fallout 3: Direct2Drive version crashes on startup, possibly SecuROM interferance.  Anyway you should use the native art pipeline with NIF tools for this game.
* Fallout New Vegas: You should use the native art pipeline with NIF tools for this game.