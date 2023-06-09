> ## Vision Statement

> **_Cyberean_** aims to be a short - hopefully fun - pixel art puzzle game modelled after and expanding on the classic _Boulder Dash_ (1984). 

> **_Cyberean_** takes place in a 'slavonicised' cyberspace, in which the player has to overcome certain obstacles, in order to pursue their goal - changing the course of the country's fate. The game heavily emphasises its artistic design, both in graphics and audio, featuring its own and unique soundtrack.

# I Core Concept

At its core, **_Cyberean_** is a singlescreen cyberpunk _Boulder Dash_-like game, playing around the concept of multiple - and manipulatable - "gravity" directions as well as a slightly expanded enemy pool working together to create medium-sized fun puzzles in a unique and artistically appealing environment.

# II Setting & Story

## II.1 How it came to be

## II.2 Setting

The game is set in a post-realistic cyberpunk (and therefore very much at least proto-dystopian) Siberian autocratic state (*cough* 2078 *cough*), which currently is clamping down on alternate and non-system-conformative life styles.
The gameplay itself will take place entirely inside this state's rundown and partially corrupted cyberspace.

## II.3 Story

You take on the role of a member of the - albeit now defunct - band _Cyberean_, which hasn't made itself many friends among the corrupt techno-autocratic regime. One day your music gets apparently wiped from existence and your band members seem to have mysteriously disappeared as well (-> censorship (for Ashraf)). You decide that you can't let the bad guys win and delete years of your creative expression from history's face - and you also owe it to your fans, don't you?

You use your slavic hacker skills to dive into the dangerous place that is the Siberian cyberspace where you hope to find traces of both your music and your lost band mates.

***

Each level you recover the signature song of one of your former partners in crime alongside a lead to their whereabouts; each time you have to dive deeper, each time the government and the associated big corps invest more to stop your endeavours.

# III Visual Style

**[Киберпанк]** 

## III.1 Conceptual

## III.2 Practical

### III.2.1 Colour palette

### III.2.2 Tile design

### III.2.3 Character & enemy design

# IV Mechanics

## IV.1 Core

As per our given objective, the core mechanics and thus partially the gameloop are 'heavily inspired' by the classic title _Boulder Dash_ (1984) by Peter Liepa and Chris Gray. However, **_Cyberean_** doesn't differ only in matters of aesthetics, though; it instead modifies and builds upon the original's core mechanics and adds some of its own.

### IV.1.1 The scope and pace of things

**_Cyberean_** is a single, fixed screen game, working around a target resolution of 1280x960p (40x30 32x32p tiles).
> Substracting a frame (32p width) and an additional GUI bar (64p width) at the bottom of the game screen this leaves room for levels of 38x27 tiles.

It's further designed around an interval system [of 8 refreshes/s?], limiting the avatar's speed to 2 tiles per second, with enemy movement balanced accordingly.

### IV.1.2 _Boulder Dash_ core gameplay

> In the following, the mechanics and principles that are more or less taken directly from - or can be found almost identically in - the original, are listed.

**_Cyberean_** is entirely tile-based, meaning that every action - movement, collision, damaging effects etc. - on screen is tied to specific _tiles_ (32x32p), never individual pixels.
The player controls an avatar which occupies one tile itself and moves said avatar freely - well, limited to horizontal and vertical - through a space that is made up entirely out of one-tile-spaces/objects as well.
Fundamentally, the level space consists of 3 different subsets of tiles: **1)**'clear' space which does not impair the movement of both player and enemies/objects; **2)** 'filled' space which does impair the movement **but** which can be _cleared_ by the avatar - usually simply by moving onto it; **3)** 'blocked' space which impairs movement and is not clearable by the player (without the usage of special tools at least).

The goal of the game(s) lies in moving through a given space, collecting a given number of items - in **_Cyberean_** consisting of/represented by golden notes - that are located in increasingly more difficult to reach positions throughout the level.

Both _Boulder Dash_ and **_Cyberean_** feature a variety of obstacles - some of which can/must be used to the player's advantage - but they will get talked about in appropriate detail in section IV.1.2.

Should the player succumb to one of the more dangerous obstacles, they will loose 1 out of 3 lives; resetting them to the spawn of the level they're currently in.

Clearing a level will reset the number of lives to the initial 3.

Should he run out of lives, he'll be presented with a game over screen (s. under VI), through which he'll be able to either return to the main menu, retry (the level he failed in/at) or quit the game.

### IV.1.3 Obstacles

#### Data-chan (the 'boulders')

Obstacles primarily come in the form of objects which are impassable, but movable by the level's "physics", in _Boulder Dash_ terms meaning that they will "fall" towards the bottom of the screen if there's a path of 'clear' space available (the tile occupied by the avatar does NOT count as clear); in **_Cyberean_** terms meaning they'll follow the data stream in whichever direction that may lead (more on that in IV.2).
These physics rules are expanded on, by two (or more) boulders stacked on top of each other not being stable, causing the upper ones to "slide down" to the sides. Should the falling boulders hit the avatar it will cost the player a life.
**_Cyberean_** primarily only removes the avatar's option to move the objects that Rockford has in _Boulder Dash_, attempting to move into a tile occupied by Data-chan, it will behave the same as if the tile was 'blocked'.

> It's important to remember at this point, that enemies - broken down - are nothing more than obstacles following their own "physics" aka a certain behavioural pattern.
Data-chans are enemies in a sense.

##### Data-streams [CONCEPT!]

Level 3 & 4 feature data streams, where Data-chan clusters will respawn at the edges of the level and therefor pass continuously - meaning 'in continuous intervals - through the level along pre-cleared paths.

**_Cyberean_** further features a small variety of additional obstacles/enemies:

#### Firewall

Firewalls (1xn; 0<n<6) occupy a line of tiles of a certain length and move consistently back and forth, killing the avatar should it get hit by it. Firewalls of different size feature different speeds; longer firewalls will move slower, shorter ones faster, the median firewall (with a length of 3) moving the same speed as the player avatar.

Firewalls aren't affected by the usual movement constraints; e.g. they can move across 'blocked'/wall tiles without any problem and can theoretically operate out of (level) bounds.

#### Cryptomining Bomb

The Cryptomining Bomb (1x1) acts similar to Data-chans - it will follow the flow of the data stream and is itself impassable by the avatar. However, it can be touched and further _moved/shoved_ on contact. If it 'falls' MORE than 1 tile onto an occupied (blocked/filled/occupied by avatar) tile it will detonate, potentially affecting a 3x3 space around it - limited by 'blocked'/wall tiles, destroying everything - including enemies - except 'blocked'/wall tiles and firewalls. and potentially killing the avatar. The explosion will also trigger any other cryptomining bomb that's affected by it, potentially causing a chain reaction.
[On some levels there are bomb dispensers that will respawn their linked bomb once the initial one detonates.]

#### Malware

Malware (1x3) lies dormant until a player sets them free as in clears a path to them. Once that's given, the Malware will chase after the avatar for a certain amount of tiles until it disintegrates into its 3 1-tile versions of itself, which spreads rapidly in a random zig-zag course for 3 tiles, ignoring collision and potentially setting off bombs. Any contact will kill the avatar.

#### Rogue Antivirus

The Rogue Antivirus (1x1) patrols the level along the borders of clear space it has access to, killing the avatar should it get caught.

#### Corp Antivirus [ON HOLD!]

The Corp Antivirus (1x1) will - after a short delay - lock onto the avatar and try to reach it. It has access to the same tiles as it (aka it can 'clear' tiles on its own, but at much reduced speed) - it will mark a tile it's working on and not unlock from the target tile until it's cleared - but will do so withouth second thoughts, potentially killing itself on contact with mines or Malware. It's not affected in any way by firewalls and rogue antivirus programs.
Should a Corp Antivirus die to environmental hazards it will respawn at its initial location after a short amount of time.

## IV.2 Unique / new mechanics

Each level has a unique and sometimes changing "gravity system" - changing data streams. For example, level _X_ might feature an upward stream in the right lower corner, while the rest of the level 'flows' towards the left side of the screen, while level _Z_ might feature a generally downwards data flow direction with a middle section switching between left- and right.
[MAYBE] the avatar can also move on certain tiles to switch the direction of a linked data stream manually.

> The flow direction of each data stream will be signalled by - more or less subtle - back/foreground movement on the corresponding tiles. 

# V Game Progression

_Cyberean_ aims to introduce its mechanics through direct experience rather than special tutorials or something similar.
Both story and gameplay start out rather tranquil and relaxed and complexity increases until the final level by combining mechanics previously (hopefully) made familiar to the player and introducing one or two new ones each stage.
The basic rules always stay the same - player movement, enemy behaviour etc.; aimed for complexity must be achieved through level design alone.

### Level I

The first level introduces Data-chan / the boulders as well as relatively static enemies in form of the rogue antivirus and the firewall, both of which are relatively easy to avoid, and exclusively features puzzling/maneuvering sequences contained to/in specific small areas of the map (and therefor not, potentially, negatively impacting others).

Puzzle solving through and - generally - usage of the 'gravity switch' mechanic is rather limited; the player must only understand it and practice it once or twice so they get to understand the mechanic.

### Level II

Level II requires the player to think much further ahead than in the first level and uses more gravity switches, which are used in tandem with the newly introduced enemy - the cryptobomb - to create the level's puzzles.

The player must learn how the bombs work, that they can be used to his advantage and how to predict data-flow linked behaviour to a bigger extent than in the previous level.

### Level III

Level III introduces the most aggressive enemy type, the Malware, which is first 'experienced' by the player in an environment that will keep them safe while still being able to learn the simple aggression behaviour.

After this area, the player is confronted by multiple puzzles, requiring knowledge acquired by playing through the previous game segments, albeit in a relatively clearly communicated and laid out manner.

An additional 'gimmick' in the form of data streams (s. IV.1.3) is introduced as well which adds more dynamic to the screen that must be worked around by the player.

### Level IV

Level IV doesn't introduce new mechanics but instead combines all previous challenges in a more chaotic way, challenging the player to use their hitherto gained knowledge and skills of the game environment to their best capabilities.

Level IV features a lot of gravity switches and areas reliant on proper handling of them; the first stage to feature _kinda_ 'mean-spirited' traps by intentionally clustering a lot of elements together.

# VI Global States

### Title Screen [?]

[DEPENDING ON ARTISTS!] When started, the game will initially display a photogenic title screen, only displaying the game logo and a small 'press space to continue' message on top of a aesthetically pleasing background.

Following the instruction, the player will enter the main menu screen.

### Main Menu

Features top-to-bottom menu points (again under the game logo, placed on top of an animated background).

-> Play

-> Music Library

-> Level Selection

-> Options

-> Quit

'Play' will send the player into the main game, beginning with the intro story sequence.
'Music Library', 'Level Selection' and 'Options' will send the user to the respective sub-menus (s. further down).
'Quit' closes the game.

### Options

The options menu consists of:

-> Two adjustable volume bars; one for SFX and one for the in-game music.

-> An appropriate picture explaining the control scheme for those who are too lazy to try.

-> A 'return to main menu'/'return to game' option, depending on through which the player entered.

### Level Selection

The level selection menu will consist of 4 boxes where each _cleared_ level will find a place, represented by a small picture.
The player can select one of the boxes using WASD and - by pressing space/enter - select a level to play, which they'll get thrown into directly, bypassing any story sequence up until that point.

Additionally, the player may choose to return to the main menu.

### Music Library

The music library menu will - similar to the level selection - consist of [???] boxes, each containing the music track for the menus [?] and later on the cleared levels.

Likewise, it also features a button enabling return to the main menu.

### Pause Menu / Interface

The pause menu - accessible by pressing esc during story or gameplay sequences in the main game - consists of a desaturising overlay and a simplistic top-to-bottom list menu (centered on the screen), featuring:

-> Continue (continues the game).

-> Options (leads to the options menu).

-> Main Menu (leads to the main menu).

-> Quit Game (which closes the application).

### Game Over

The game over screen consists of [a simple black screen?] with the corp logo and a 'GAME OVER' message, both in red and - after a short delay - appearing buttons 'Quit', 'Return to Main Menu' and 'Retry', the last of which will restart the current level, returning the stage to its original state and the player's lives to 3.

# VII Controls

_Cyberean_ is played entirely via keyboard - more precisely _esc_, _W A S D_ and _space_ interchangably with _enter_.

WASD is used to navigate through both the simple menu spaces and the levels themselves, the four different keys appropriately linked to one of the four movement directions for the avatar (W - up, S - down, A - left, D - right).

> A & D are also used to adjust volume settings in the options menu!

Escape will be usable through gameplay and story sequences in order to pause the game / access the pause menu.

The space bar and enter key are used interchangably to select menu points.

# VIII User Interface

## VIII.1 Graphical

While central gameplay info shall be relayed within the game space itself, the player will be provided with additional basic info through an info bar at the bottom of the screen, featuring - from left to right - an objective counter (x/y), a stage counter  and a lives/remaining tries counter (z), made up of both a numerical counter and a classic hearts collection.

## VIII.2 Audio

### VIII.2.1 Cues & Feedback

The audioscape is to be kept relatively minimal as to not a) distract the player and b) take away from the music.

The player/avatar himself will only cause three distinct sounds:
1. a basic tap sound when traversing already cleared tiles.
2. a [???] sound when clearing and subsequently moving onto hitherto filled tiles.
3. a bumping sound when trying (and failing) to move onto blocked tiles (/or Data-chans).

Enemies will be silent unless they _take action_ by a) activating (Malware, Corp Antivirus) or b) triggering their despawn effects (Cryptobombs detonation, Malware dispersion, Corp Antivirus deactivation).

Collecting objectives [and activating switches] also comes with a distinct sound.

### VIII.2.2 The Music

The music will be composed in the DAW "Jummbox". The DAW has a built-in Chiptune and Synthesizer mixer which allows us to capture the dystopian/cyberpunk style. The music will be mainly based around the minor scale and will have characteristics of being futuristic, electronic, and catchy.

#### Main Menu/Theme Song

https://tinyurl.com/2p5x6c5t

#### Level I

https://tinyurl.com/28b7jl6a

#### Level II

https://tinyurl.com/2gth7l9f

#### Level III
(konzept)
https://tinyurl.com/2nnk9fny

#### Level IV

#### Song for story sections / dialogue screens


# IX Technicalities

## IX.1 Specs

## IX.2 Target Systems

# X Market Prospects

## X.1 Target Audience

The game doesn't necessarily 'target' a specific audience group, but it's supposed to create special interest among indie game and pixel art fans in general, possibly increased for those with a faible for cyberpunk, original MIDI music, retro enthusiasts and/or puzzlers.

## X.2 Selling Points

[UNIQUE SETTING with appropriate ART & MUSIC] [SHORT BUT ENGAGING STORY (that doesn't take itself _too_ seriously unlike some other cyberpunk content)]