Former fork of Freak Fortress 2 1.10.x that had all of the updates from the main fork, as well as QOL improvements that made things easier to maintain and configure.

Used exclusively on Big Bang Gamers Freak Fortress 2 servers, and a few partner communities until BBG's shutdown in November 17, 2016.

This fork is obsolete and only serves as an archive documenting the changes done when this was forked from 1.10.3, while integrating bugfixes and improvements that were introduced in later public releases through 1.10.14
In terms of updates from the main build, 1.49 was identical to 1.10.12, although a later build included the updates from 1.10.13 and 1.10.14, while retaining the same version number.

For the latest version of Freak Fortress 2, check out the **[Freak Fortress 2 Rewrite](https://github.com/Batfoxkid/Freak-Fortress-2-Rewrite)** page, a rewrite of Freak Fortress 2 by **[BatFoxKid](https://github.com/Batfoxkid)**.
Many features and improvements from this fork were carried over and/or enhanced for the rewrite.


## **1.49 - August 27, 2016**

1. [Source Code] Source code is now a modular design (SHADoW)

## **1.48 - August 18, 2016**

1. [Gameplay] A single bot will spawn if human players connected are below 2 (SHADoW)
2. [Configs] Song time can now also be defined as MM:SS:MS (eg: 180.0 or 3:00:00) (SHADoW)
3. [Configs] Song time now displays on !ff2tracklist (SHADoW)
4. [Core] Added support for RTD 2! (SHADoW)
5. [Gameplay] Reduced shield health to 700 from 1000 (SHADoW)
6. [Gameplay] Reduced damage resistance of shields from 50% to 25%(SHADoW)
7. [Configs] Added translations support for default UNKNOWN song/artist info (SHADoW)

## **1.47 - June 8, 2016**

1. [Commands] Added 'ff2_start_music' and updated 'ff2_stop_music' (SHADoW/Wliu)
2. [Gameplay] Boss ability tooltips are now hint texts (SHADoW)
3. [Gameplay] If taunting to rage, perform your weapon taunt to use RAGE (SHADoW)

## **1.46 - June 1, 2016**

1. [Configs] Added manual tagging of boss themes (SHADoW)
2. [Core] Rewrote FF2's clusterf\*\*ked cookie system (SHADoW)
3. [Core] FF2 music volume can now be adjusted with TF2's music volume slider (Deathreus)
4. [Core] Hopefully fixed a critical issue with VSH map switching (SHADoW from Haxray)
5. [Core] Fixed occasional empty win score (naydef)

## **1.45 - April 14, 2016**

1\. [Gameplay] Fixed a serious exploit related to weightdown and ubercharge rages (SHADoW)

## **1.44 - April 8, 2016**

1. [Gameplay] Removed damage resistance upon melee hit when using a shield (SHADoW)
2. [Gameplay] Fixed RAGE not being reset when round is over (SHADoW)
3. [Gameplay] Fixed a serious exploit with 'rage_matrix_attack' (naydef)
4. [Natives] Added FF2\_{Get|Set}ClientDifficultyLevel (SHADoW)

## **1.43 - March 22, 2016**

1. [Gameplay] Shields no longer break on a single melee hit (SHADoW)
2. [Gameplay] Shields absorb 50% non-melee damage, 25% melee damage (SHADoW)
3. [Gameplay] Shields slowly lose damage resistance as shield health lowers (SHADoW)
4. [Core] Fixed health not being shown properly before round starts (Wliu)

## **1.42 - March 12, 2016**

1. [Core] Fixed rage damage being accidentally set x10 when not in x10 mode (SHADoW)
2. [Gameplay] Updated cloak and dead ringer damage code (Wliu)
3. [Gameplay] 'ff2_alive' now also prints in chat (Wliu)
4. [Gameplay] Fixed shields not blocking lethal damage (SHADoW)
5. [Gameplay] Shields now protect against minion damage (SHADoW)
6. [Gameplay] Shields now block a single lethal hit or melee hit, and has a health bar (SHADoW)
7. [Gameplay] Shields will block a single hit upon its HP being completely depleted (SHADoW)
8. [Gameplay] Shields offer 50% damage resistance until its HP is completely depleted (SHADoW)
9. [HUD] Fixed tooltips for activating charged abilities never displaying...again (SHADoW)

## **1.41 - February 15, 2016**

1. [Core] Added support for TF2x10 (SHADoW)
2. [Configs] Boss weapons can now use custom models: (SHADoW)
   - 'worldmodel' is general world model
   - 'pyrovision' is pyrovision world model
   - 'halloweenvision' is halloween world model
   - 'romevision' is romevision world model
3. [HUD] Some TF2-style notifications now use TF2-style tooltips (naydef/SHADoW)
4. [HUD] Fixed tooltips for activating charged abilities never showing (SHADoW)
5. [Core] OnTakeDamage -> OntakeDamageAlive (Wliu)
6. [Core] OnTakeDamagePost -> OntakeDamageAlivePost (Wliu)
7. [Core] Backported latest FF2 v2 BETA functions (SHADoW)

## **1.40 - February 3, 2016**

1. [Configs] Weapon quality can now be set with 'quality' (SHADoW)
2. [Configs] Weapon level can now be set with 'level' (SHADoW)
3. [Configs] Default weapon quality is now 'Collectors', from 'Unusual' (SHADoW)
4. [Configs] Default weapon level is now 101, from 100 (SHADoW)
5. [Gameplay] Minor cosmetic changes to HUD effects (SHADoW)
6. [Core] Damage tripling is no longer handled internally (SHADoW)
7. [Gameplay] !ff2difficulty now lets you change boss difficulty (as boss) (SHADoW)
8. [Configs] 'rage\_{stun|stunsg}' now allows the delay between activating to be set via 'arg2' (SHADoW)
9. [Core] Limited support for v2 configs and subplugins has been added (SHADoW)
10. [Server] Fixed server crashes related to 'game_text_tf' entities (naydef)
11. [Natives] Fixed FF2_Get{Alive|Boss}Players returning the wrong values (SHADoW)
12. [HUD] Hint texts now use TF2-style messages, unless only 1 alive player remains (SHADoW)
13. [Natives] All natives now have a public analogue for using reflection (SHADoW from sarysa)
14. [Gameplay] Bots no longer count towards boss kills / bosses slain (SHADoW)
15. [Gameplay] Now auto-detects if minimal hud is being used! (naydef)
16. [Gameplay] Boss HP now compensated when their companion is missing. (SHADoW)
17. [Subplugins] 'default_abilities' now manages damage tripling (SHADoW)
18. [Abilities] Added 'special_notripledamage' to disable damage tripling for a boss (SHADoW)
19. [Core] Rewrote boss BGM code & fixed FF2_StartMusic (Wliu/SHADoW)
20. [Core] Fixed FF2_StopMusic not ending BGM if changed via FF2_OnMusic (SHADoW)

## **1.39 - January 4, 2016**

1. [Gameplay] The StatTrak update is here! (SHADoW)
2. [Preferences] Preferences no longer reset if plugin is reloaded/late loaded! (SHADoW)
3. [Gameplay] FF2 now automagically detects if a boss has no valid weapon, and re-equips them (SHADoW)

## **1.38 - December 29, 2015**

1. [Gameplay] Boss weapons are no longer invisible, if show is set to 1 (naydef)
2. [Gameplay] Fixed spy backstab animations being broken (Dalix)

## **1.37 - December 5, 2015**

1. [Gameplay] Spectators now see glow on players and bosses (SHADoW)
2. [Gameplay] Prevent wallclimb from working on clip brushes (Starblaster64)
3. [Gameplay] Workaround for TF2-bug with Ubercharge implemented (Chdata/Starblaster64)
4. [Gameplay] Fixed boss RPS damage being broken...yet again (SHADoW)

## **1.36 - October 31, 2015**

1. [ConVars] 'ff2_default_health' sets default v1 HP formula (SHADoW)
2. [ConVars] 'ff2_default_ragedamage' sets default rage damage (SHADoW)
3. [ConVars] 'ff2_default_movespeed' sets default boss speed (SHADoW)
4. [ConVars] 'ff2_default_ragedist' sets default rage distance (SHADoW)
5. [ConVars] 'ff2_medieval_hp_divider' sets boss health divider for medieval mode (SHADoW)
6. [Gameplay] Fixed boss RPS damage being broken...again (SHADoW)
7. [Gameplay] Removed Huntsman taunt cooldown and re-enabled dead ringer speed buff (SHADoW)
8. [Configs] Added forward compatibility with FF2 v2 configs (SHADoW)
9. [Prefs] Added option to disable bosses / companions for 1 map duration (SHADoW)
10. [Configs] Added '{red|green|blue|alpha}' as a boss weapon config option (SHADoW)
11. [Gameplay] Queue points are no longer reset if queue points are disabled (SHADoW)
12. [ConVars] 'ff2_dmg_kstreak' sets minimum damage to increase killstreak count (SHADoW)
13. [Core] Minor code tweaks (SHADoW)

## **1.35 - September 26, 2015**

1. [Commands] Added '{hale|ff2}\_select' to make a player the next boss (SHADoW from Chdata)
2. [Gameplay] Boss RPS now counts towards player's damage properly based on HP left (SHADoW)
3. [Gameplay] Hopefully fixed glow not working correctly (SHADoW)
4. [Server] Fixed unexpected reloads not ending the current active round (SHADoW)
5. [Configs] Fixed charset voting (Wliu)
6. [Dev] Added 'ff2_developermode' to enable FF2 developer commands (SHADoW93)
7. [Dev Commands] Added '{ff2|hale}\_set{rage|charge}' (SHADoW93 from Chdata)
8. [Dev Commands] Added '{ff2|hale}\_setinfiniterage' (SHADoW from Chdata)
9. [Maps] Fixed map blacklist not working correctly sometimes (SHADoW)

## **1.34 - August 25, 2015**

1. [Configs] Moved non-boss configs to 'data/freak_fortress_2' (SHADoW)
2. [Weapons] Weapon configs are no longer hardcoded, and are now in 'weapons.cfg' (SHADoW)
3. [Maps] Blacklisted maps specified on 'spawn_teleport_blacklist' will teleport the boss to the nearest CP (SHADoW)
4. [Configs] Bosses can now be hidden from '!ff2boss' by setting 'hidden' to 1 on their config (SHADoW)
5. [Maps] PropHunt & Deathrun maps are now treated as VSH maps (SHADoW)
6. [Configs] Added 'override' sections to force files to download in those sections (SHADoW)
7. Weapon checks should be a lot more smoother now (SHADoW)
8. [Configs] 'sound\_' and 'catch_phrase' sections will now be automatically added to downloads table (SHADoW)
9. [Configs] Missing phy files will no longer be logged (SHADoW)
10. [Server] Added 'ff2_reloadweapons' and 'ff2_reloadconfigs' commands (SHADoW)
11. [Bosses] Fixed companion lives and rage damage not being set (Wliu)
12. [Configs] Added 'skip_filechecks' option to bypass file checks (SHADoW)
13. [Server] FF2-related logs are now logged in 'logs/freak_fortress_2' (SHADoW)
14. [Players] Fixed disconnecting bosses ending rounds on multiboss rounds (SHADoW)
15. [Dev] New include file - 'freak_fortress_2_extras.inc' (SHADoW)

## **1.33 - August 6, 2015**

1. [Players] Fixed living spectator bugs...again - see #11 for details (SHADoW)
2. [Dev] TF2_RegeneratePlayer can now be used to regenerate a boss's weapon loadout - see #11 for details (SHADoW)
3. Fixed 'companion' section being case-sensitive (SHADoW)
4. [Dev] Added 'preset' bool to FF2_OnSpecialSelected (Wliu)
5. [Players] Market Gardener & Ullapool Caber can only crit while blast jumping (SHADoW)
6. [Players] Minions now have the same minicrit / crit boost restrictions (SHADoW)
7. Fixed the first boss option on !ff2boss list returning a random boss (Wliu/Lawd)
8. Countdown timer is now color-coded (SHADoW)
9. [Configs] Fixed 'bossteam' option endlessly switching teams if setting is 1 (SHADoW)
10. [Players] Lowered huntsman skewer taunt cooldown from 10 seconds to 7 (SHADoW)
11. 'post_inventory_application' is now used to execute Make{Boss|NotBoss} (SHADoW)
12. Overtime mode activates if countdown timer expires while capping a point (SHADoW)
13. [Server] New cvar - 'ff2_countdown_overtime' - determines if #12 would fire (SHADoW)
14. Fixed and rebalanced blutsauger and scorch shot (SHADoW)
15. Fixed server name not updating when FF2 is inactive or when a round ends (SHADoW)

## **1.32 - July 25, 2015**

1. [Players] Replaced Sniper Rifle crits with triple damage (Wliu)
2. [Players] Fixed Gun Mettle Medigun skins being replaced by a normal medigun (SHADoW)
3. [Players] The Huntsman skewer taunt now has a cooldown between uses (SHADoW)
4. [Bosses] Fixed boss anchor not working properly (SHADoW)
5. [Players] Sandviches provide temporary damage protection while being consumed (SHADoW)
6. [Players] Air strike grants full crits while blast jumping, minicrits if parachuting (SHADoW)
7. [Players] Fixed certain weapons not getting their stats overriden (SHADoW)
8. [Bosses] Fixed stun scaling always returning solo-raging (SHADoW)

## **1.31 - July 14, 2015**

1. [Players] Reverted Gunslinger buffs (SHADoW)
2. [Players] Reverted some Valve weapon buffs/nerfs and allowed Natascha to be used (SHADoW)
3. [Bosses] Fixed 1st round bosses not getting all of their health (SHADoW)
4. [Bosses] Stun rage duration is now scaled by players caught in radius, duration arg is max length (SHADoW)
5. [Bosses] Fixed first person weapon animation bugs (Chdata)
6. [Players] Disabled dropping weapons during boss rounds (sarysa/Starblaster64)
7. [Bosses] Fixed a bug with teleport particles not working properly (Wliu from M76030)
8. [Bosses] Fixed a bug with teleport sounds not playing properly (Wliu from M76030)
9. [Players] Whitelisted new Gun Mettle cosmetic weapon skins (SHADoW)
10. [Players] Cloak and dagger is now an invis-watch reskin (SHADoW)
11. [Players] Updated Big Earner to provide a momentary speed boost upon backstab (Starblaster64)
12. [Players] Cloak and dagger is now an invis-watch reskin (SHADoW)
13. [Bosses] Fixed teleport to spawn firing before a round starts if a boss congas/kazotsky kicks to a harmful location (SHADoW)
14. [Players] Fixed Sydney Sleeper subtracting RAGE (Starblaster64)
15. [Players] Spies can no longer get cloak from dispensers while cloaked (Chdata)
16. [Bosses] Fixed large amounts of damage insta-killing multi-life bosses (Wliu)
17. [Players] Dead Ringer will reduce incoming damage to 62 while cloaked. No speed boost on feign death.(Chdata)
18. [Players] All invis watch types will reduce other incoming damage by 90pct.(Starblaster64)
19. [Players] Diamondback revenge crits on stab reduced from 3 -> 2.(Chdata)

## **1.30 - June 19, 2015**

1. Replaced many, many timers (SHADoW)
2. Added market gardener/caber/goomba/killstreak killfeed counters (SHADoW)
3. Short circuit stuns have 3 second delay between uses (SHADoW)
4. !ff2boss can now specify a boss's name to select a boss (SHADoW)
5. Hitting the boss with disciplinary action gives you 5 sec speed buff (Chdata from VSH)
6. RPS is now all-or-nothing (SHADoW from BBG_Theory)
7. RPS will now add/subtract queue points if playing against a minion or teammate (SHADoW)
8. Fixed invalid client errors with 'easter_abilities' (Wliu)
9. Stun rage lasts 1/2 the duration if used for solo raging, and will print serverwide notifcation (SHADoW)
10. Added command !ff2\_{load|reload}charset (REQUIRES CHEATS FLAG) (SHADoW)

## **1.29 - May 23, 2015**

1. Companion selection is now random & no longer based on queue points (SHADoW)
2. Optimized FF2 to allow late load / reload (SHADoW)
3. Boss notification panel no longer interferes with any active votes (SHADoW)
4. Added 'FF2FLAG_DISABLE_SPEED_MANAGEMENT' flag to disable FF2's speed management (SHADoW)
5. Added 'FF2FLAG_DISABLE_WEAPON_MANAGEMENT' flag to disable FF2's default weapon attributes (SHADoW)

## **1.28 - May 15, 2015**

1. Increased airblast cost from 20 to 25 for flamethrowers (except backburner)(SHADoW)
2. Allowed 'ff2_reload_subplugins' to reload a specific subplugin (SHADoW)
3. Fixed bosses with the {AMMO|HEALTH} pickups flag not being able to pick up ammo/health (SHADoW)
4. Integrated FF2 Toggle / Reset Points option into !ff2boss menu & added 'Random' option (SHADoW)
5. Added 'sound_ability_serverwide' for serverwide RAGE sound (SHADoW)

## **1.27 - May 10, 2015**

1. Goomba Stomp, Market Garden, Caber Stab & Backstab now show boss's name (SHADoW)
2. Added 'ff2_votecharset' to manually start a charset vote (SHADoW)
3. Auto-adjust environmental damage if extremely lethal to the boss (SHADoW)
4. Added config option to set ammo / clip to a boss weapon (SHADoW)
5. Added config option to enable / disable HP formula compatibility mode (SHADoW)

## **1.26 - May 5, 2015**

1. 'ff2_addpoints' now targets player using the command if no target is specified (SHADoW)
2. Fixed teleport to spawn not firing sometimes (SHADoW)
3. Optimized team switching code (SHADoW)
4. Created cvar to enable/disable spellbooks on-the-fly (SHADoW)
5. Hopefully fixed taunt condition sometimes not being removed if activating RAGE via taunting (SHADoW)

## **1.25 - April 30, 2015**

6. Block 'Medic!' voice line when activating RAGE via calling for medic (SHADoW)
7. Block healing while wallclimbing (SHADoW)
8. Fixed bosses not being able to to mark players for death (SHADoW)
9. Bosses can no longer taunt for crits (SHADoW)
10. Fixed companions losing queue points (SHADoW)

## **1.24 - April 18, 2015**

1. Prevent RAGE from exceeding 100pct (SHADoW)
2. Jarate/Mad Milk & reskins now removes 25pct RAGE, up from 8pct (SHADoW)
3. Bonk! Atomic Punch: Marked for death & slowdown for 10 secs after effect wears off (SHADoW/Cpt.Haxray)
4. Gunslinger: +100pct Sentry Range / Building Health (SHADoW)
5. Gunboats: Now also deals 3x fall damage to player landed on (SHADoW)
6. Blutsauger: +1 HP on-hit, no health regen, +1% uber per hit (SHADoW)
7. Pain train: +25% damage, +5 sec bleed on-hit, self-damage on-miss (SHADoW)
8. Sun-on-a-stick: ignite players on-hit, self-damage on-miss (SHADoW)
9. Bottle & Scottish Handshake: bleed on-hit if broken (SHADoW)
10. Ullapool 'airstabs' will no longer count towards detonation limit (SHADoW)

## **1.23 - April 12, 2015**

1. Prevent non-existent files from attempting to download (SHADoW)
2. Updated 'mod_download' to download .phy files, if it exists (SHADoW)
3. Tweaked teleport to spawn to only fire if damage is at least 450 (SHADoW)
4. Added warning for non-existent files for easier boss config management (SHADoW)
5. Fixed 'FF2_PreAbility' causing server crashes (WildCard65)
6. Ali Baba's Wee Booties & The Bootlegger now deals 3x fall damage to the player landed on (SHADoW)
7. Fixed toolbox and sappers not having its netpprops attached if specified as a boss weapon (SHADoW)
8. Update boss replacement to also replace companions if a companion disconnects (SHADoW)
9. Fixed slot not being passed in UseAbility when slot>=1 (Wliu from WildCard65)
10. Fixed status not being passed to FF2_OnAbility (Wliu)
11. Allowed 'Special' key (+attack3) to be used as a 'buttonmode' for abilities (SHADoW)
12. Changed countdown timer text color from white to red (SHADoW)

## **1.22 - April 8, 2015**

1. Hopefully fixed living spectator bug (SHADoW)
2. Boss disconnects? Surprise! Next person with most points takes over! (SHADoW)
3. Fixed boss BGM's failing to stop correctly (SHADoW)
4. Fixed sound_nextlife not playing (SHADoW)
5. Fixed life loss notification not showing (SHADoW)
6. Victim's name now shows when a boss goombas a player instead of 'you goomba stomped somebody' (SHADoW)
7. Reduced blast radius on rocket launchers on Deathrun (SHADoW)
8. Lowered jump height nerf to -50%, added self-damage of 100% on rocket launchers on Deathrun (SHADoW)
9. Added Ullapool Caber 'airstabs' (only triggers if stickbomb hasn't been detonated yet - functions similar to market gardening)(SHADoW/VoiDeD)

## **1.21 - April 5, 2015**

1. Disabled spy cloaks on Deathrun (SHADoW)
2. Allowed Amputator to be used on Deathrun, but strips their medigun (SHADoW)
3. Bosses no longer get 200% damage bonus on Deathrun (SHADoW)
4. Blast jump height once again nerfed to -70% on Deathrun(SHADoW)
5. Disabled spellbooks on Deathrun (SHADoW)
6. !ff2_stop_music can now target specific clients (Wliu)
7. Fixed BGMs playing on maps that contain map music (SHADoW)
8. Rebalanced market-gardener backstabs (Chdata from VSH 1.52)
9. KGB retains GRU stats but no longer visually looks like GRU (Starblaster64)
10. Players must now land on ground after market gardening the boss before attempting market gardening again (Chdata from VSH 1.52)
11. Parachuting reduces market garden dmg by 33% and disables your parachute (Chdata from VSH 1.52)
12. Maps without health/ammo now randomly spawn some in spawn (Chdata from VSH 1.52)
13. Boss is now teleported to a random spawn when touching a 'trigger_hurt' location (Chdata/sarysa)
14. Fixed Dead ringer notifier not showing properly (SHADoW)
15. Fixed life loss abilities triggering while round is inactive (SHADoW)

## **1.20 - March 26, 2015**

1. Updated the default health formula to match VSH's (Wliu)
2. Fixed charset voting again (Wliu from SHADoW)
3. Lowered required damage to increase killstreak count to 200 from 500 (SHADoW)
4. Fixed bravejump sounds not playing (Wliu from Maximilian\_)
5. [Server] Fixed 'UTIL_SetModel not precached' crashes-see #6 for the underlying fix (SHADoW/Wliu)
6. [Dev] FF2_GetBossIndex now makes sure the client index passed is valid (Wliu)
7. [Dev] Rewrote the health formula parser and fixed a few bugs along the way (WildCard65)
8. Improved next boss notification panel (SHADoW)

## **1.19 - March 22, 2015**

1. Added next boss notification panel (SHADoW)
2. Bosses can now anchor themselves by ducking for knockback protection (SHADoW)
3. Player deaths on traps will be credited as boss kills on Deathrun (SHADoW)
4. Every 500 damage now increases killstreak count (SHADoW)
5. Integrated boss toggle & boss selection into FF2(SHADoW)
6. Allowed B.A.S.E Jumper to be used on Deathrun (SHADoW)
7. Lowered Deathrun push force nerf (SHADoW)
8. B.A.S.E Jumper will make a client bleed as long as parachute is active on Deathrun (SHADoW)
9. Rocket & Sticky Jumper will now function as a reskinned version of stock but with greater push force (SHADoW)
10. Added Dead Ringer Notifier (Chdata from VSH)

## **1.18 - March 17, 2015**

1. 'ff2_alive' now also shows boss player's name (Wliu)
2. Fixed 'sound_fail' playing if a boss wins (SHADoW)
3. Fixed Mantreads effect killing bosses on rare occasions (SHADoW)
4. Snipers can now climb walls with any melee weapon (Various from VSH)

## **1.17 - March 7, 2015**

1. Fixed issues with slo-mo RAGES (Wliu)
2. Moved most texts to in-game text panel (SHADoW)

## **1.16 - March 6, 2015**

1. Fixed sounds overlapping each other (SHADoW)
2. Fixed spectators becoming live players (SHADoW)
3. Fixed client crashing when live spectators were slayed (SHADoW)
4. Reverted team switching changes, which was the cause of these bugs (SHADoW)
5. Fixed Sticky Launcher being given on Deathrun maps (SHADoW)

## **1.15 - March 4, 2015**

1. Fixed Festive SMG not getting crigs (Wliu)
2. Updated FF2\_{Get|Set}BossRageDamage (Wliu)
3. Fixed team switching not always respawning players properly (SHADoW)
4. Added 'bossteam' to allow specific bosses to use a specific team (SHADoW)
5. Whitelisted Blutsauger & Overdose to use Syringe Gun stats (SHADoW)

## **1.14 - March 1, 2015**

1. Fixed Mantreads Stomp sometimes killing bosses if the damage is greater than their current HP (SHADoW)
2. Fixed team switching sometimes spawning a boss on RED team on blacklisted maps (SHADoW)
3. Improving team switching to cycle teams on non-blacklisted maps(SHADoW)

## **1.13 - March 1, 2015**

1. Fixed players getting overheal after winning as a boss (Wliu/FlaminSarge)
2. Rebalanced the Baby Face's Blaster (SHADoW)
3. Fixed the Baby Face's Blaster being unusable when FF2 was disabled (Wliu from Curtgust)
4. Fixed the Darwin's Danger Shield getting replaced by the SMG (Wliu)
5. Added the Tide Turner and new festive weapons to the weapon whitelist (Wliu)
6. Fixed Market Gardener backstabs (Wliu)
7. Improved class switching after you finish the round as a boss (Wliu)
8. Fixed the !ff2 command again (Wliu)
9. Fixed bosses not ducking when teleporting (CapnDev)
10. Prevented dead companion bosses from becoming clones (Wliu)
11. [Server] Fixed 'ff2_alive' never being shown (Wliu from various from 1.10.4 commit)
12. [Server] Fixed invalid healthbar errors (Wliu from ClassicGuzzi from 1.10.4 commit)
13. [Server] Fixed OnTakeDamage errors from spell Monoculuses (Wliu from ClassicGuzzi)
14. [Server] Added 'ff2_arena_rounds' and deprecated 'ff2_first_round' (Wliu from Spyper)
15. [Server] Added 'ff2_base_jumper_stun' to disable the parachute on stun (Wliu from SHADoW)
16. [Server] Prevented FF2 from loading if it gets loaded in the /plugins/freaks/ directory (Wliu)
17. [Dev] Fixed 'sound_fail' (Wliu from M76030 from 1.10.4 commit)
18. [Dev] Allowed companions to emit 'sound_nextlife' if they have it (Wliu from M76030
19. [Dev] Added 'sound_last_life' (Wliu from WildCard65 from 1.10.4 commit)
20. [Dev] Added FF2_OnAlivePlayersChanged and deprecated FF2_Get{Alive|Boss}Players (Wliu from SHADoW)
21. [Dev] Fixed AIOOB errors in FF2_GetBossUserId (Wliu)
22. [Dev] Improved FF2_OnSpecialSelected so that only part of a boss name is needed (Wliu )
23. [Dev] Added FF2\_{Get|Set}BossRageDamage (Wliu from WildCard65)

## **1.12 - February 23, 2015**

1. Improved compatibility with deathrun maps (SHADoW)
2. Deathrun maps will automatically load deathrun charset (SHADoW)
3. Countdown timer will not show on deathrun maps (SHADoW)
4. Client glow will not show on deathrun maps (SHADoW)
5. Restored ability to Mantreads stomp players as a boss (SHADoW)

## **1.11 - February 6, 2015 (Initial split from FF2 v1.10.3)**

1. Overhauled queue points system: 10 pts + Pts scored. Minimum damage required is 1 for base points (SHADoW)
2. Basic HP formula increased from ((460+n)\*n)^1.075 to ((760.8+n)\*n)^1.04 for stock bosses (SHADoW)
3. Minions will now duck if a summoning boss is ducking when spawning minions (SHADoW)
4. Whitelisted the Scorch Shot to receive mega detonator stats (SHADoW)
5. Engineer Teleporters are now bi-directional (SHADoW)
6. Bosses can now blast jump with their projectile weapons (SHADoW)
7. RAGE can now be activated by taunting or calling medic (SHADoW)
8. Companions should no longer lose their queue points (SHADoW)
9. Updated HHH & Headless Horseman's theme (SHADoW)
