Welcome to the flash_players_list wiki!


Name<br>Author | Flash ver.<br>language | Source | Lib | Webplayer | Supported formats | State 
---------------|------------------------|--------|-----|-----------|-------------------|-------
**[fmp](#fmp)**<br>Bad Sector                   |v9<br>|a|a|a|.mod .xm|a
**[flxmp](#flxmp)**<br>Paul Lawitzki            |a|a|a|a|.xm|a
**[Flash Mod Player](#Flash Mod Player)**<br>STG|a|a|a|a|.mod|a
**[hxMikMod](#hxMikMod)**<br>jouko|a|a|a|a|a|a
**[FLOD](#FLOD)**<br>Photon Storm|a|a|a|a|a|a
**[FLXM](#FLOD)**<br>Photon Storm|a|a|a|a|a|a
**[FLYM](#FLOD)**<br>Photon Storm|a|a|a|a|a|a
**[fl-hively]()**<br>pachuco|a|a|a|a|a|a
**[AS3 VGM Player]()**<br>Shiru|a|a|a|a|a|a
**[Flash SPC player]()**<br>hikipuro|a|a|a|a|a|a
**[Nitro In a Flash]()**<br>Henke37|a|a|a|a|a|a
**[SiON - the AS3 SoftSynth]()**<br>keim|a|a|a|a|a|a
**[8bitboy]()**<br>Andre Michelle<br>Joa Ebert       |a|a|a|a|a|a
**[FOggPlayer]()**<br>billthefarmer                  |a|a|a|a|a|a
**[anoggplayer]()**<br>mico                          |a|a|a|a|a|a
**[TinySidFlash]()**<br>UnitZeroOne                  |a|a|a|a|a|a
**[flashModPlug]()**<br>UnitZeroOne                  |a|a|a|a|a|a
**[FlashNSF]()**<br>p1xl                             |a|a|a|a|a|a
**[Syntrax Flash Player v0.1]()**<br>Reiner Van Vliet|a|a|a|a|a|a
**[Atari 2600 TIA Sound Chip]()**<br>Suese           |a|a|a|a|a|a


### fmp ### 

by Kostas "Bad Sector" Michalopoulos

Plays MOD and has basic XM support.
Precalculates song and doesn't support loops in middle of tune?
 http://runtimelegend.com/tools/fmp/
 https://github.com/badsector/fmp/




*Flash 10 and later
-flxmp by Paul Lawitzki
Plays XM. Haven't tried.
 http://code.google.com/p/flxmp/

-Flash Mod Player by STG
Plays MOD. Not exactly accurate.
 https://github.com/stg/Flash-ProTracker-Mod-Player-AS3
 http://wiki.forskningsavd.se/index.php/Flash_Mod_Player

-hxMikMod by jouko
Why do people insist on porting MikMod????? MikMod is notoriously bad in general.
.mod: high note troubles, broken effects; note retrigger is wrongly timed, portamento hiccups, no invert loop.
.s3m: somewhat decent. Spotted one case of broken vibrato.
.xm: chokes on Jeroen Tell - Stranglehold, broken envelopes. One tune actually breaks the player and prevents it from playing any tune at all
.it: doesn't even load tunes half of the time.
Conclusion: bad bad bad bad!
 http://code.google.com/p/hxmikmod/

-FLOD/FLXM/FLYM by Photon Storm
FLOD plays MOD and a few other amiga formats. Pretty good.
FLXM plays XM. Has been integrated into FLOD. Somewhat buggy.
FLYM plays AtariST register dumps. It's incomplete and has bugs.
 https://github.com/photonstorm/Flod
 http://www.photonstorm.com/flod

-fl-hively by pachuco
Plays AHX/HVL. Grows in paralell with Xeron's hively replayer.
 https://github.com/pachuco/fl-hively

-AS3 VGM Player by Shiru
VGM player. Only SN76489(Sega PSG) is supported.
Provided example tune sounds somewhat off from VGMplay.
 http://shiru.untergrund.net/code.shtml

-Flash SPC player by hikipuro
Alchemy port of Blargg's snes_spc.
Example player on page plays at wrong pitch, but only because author couldn't be arsed to use a reasmpler.
This is because replayer outputs at 32khz instead of 44.1khz. Works well otherwise.
 http://hkpr.info/flash/spcplayer/en.php

-Nitro In a Flash by Henke37
Nintendo DS .sdat player. Haven't tried.
 https://www.assembla.com/code/sdat4as/subversion/nodes/Nitro

-SiON - the AS3 SoftSynth
Claims to play MML and midi. Midi playback quality is supposedly 'questionable'. Haven't tried.
 https://sites.google.com/site/sioncenter/


*Closed-Source
-TinySidFlash
Demo app. No swc lib or source whatsoever.
 http://unitzeroone.com/blog/2009/02/12/playing-with-alchemy-c64-music-playback-on-flash-10/

-flashModPlug
Demo app. No swc lib or source whatsoever.
 http://www.unitzeroone.com/labs/flashModPlug/

-FlashNSF
Usable web player. No swc lib or source otherwise.
 http://www.p1xl.com/fun/flashnsf/

-Syntrax Flash Player v0.1 by Reiner Van Vliet
Usable webplayer.
Zip download doesn't work but you can look at site's songs.xml to see how it's used.
 http://www.finished.nl/flashsynth.html

*Miscelaneous
-Atari 2600 TIA Sound Chip for AS3 / Flash by Suese
 http://www.ludumdare.com/compo/2012/12/14/atari-2600-tia-sound-chip-for-as3-flash/


*Uncategorized
-8bitboy
http://8bitboy.popforge.de/

-Tiny'R'Sid
http://www.wothke.ch/tinyrsid/index.php/component/ars/repository/tinyrsid/tinyrsid-0-7-4

-FOggPlayer
http://foggplayer.sourceforge.net/

-anoggplayer
http://code.google.com/p/anoggplayer/