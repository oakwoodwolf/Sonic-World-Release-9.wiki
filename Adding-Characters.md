While mods let you add characters with copied movesets from the included cast, sometimes you want a character that you can entirely control.
This will show you how to add a whole new character.

For this example, I will be adding Trip, using [this mod](https://gamebanana.com/mods/503570) for the models.
# 1 - Getting the character working.
1. You will need to edit the main `Sonic World.bb` to reduce the MODCHARS_COUNT by 1, since you will be using one less slot for mods, with the new character occupying said slot.
2. Character constants are stored in `Game_Resources_Models.bb`. Under the last non-mod character (Infinite), add a new line declaring the character's constant and id:
`CHAR_TRI               = 45`
you will also need to update the CHAR_NONMODPLAYABLECOUNT to also be 45.
3. Further up in the same file, you'll see an array of ShortCharNames. Add the name under inf's yet again: `ShortCharNames$(CHAR_TRI,1) = "Tri"`.
While both the constant and name are three characters, it's not mandatory but good practice. This short name is used for finding files related to the character.
That's all the code you need to get a character running! You just need to put the model in the right spot now
4. The model file for the character should be the same as its Short name but with the .b3d extension (i.e. tri.b3d). For now, copy the mod's model file into the Character folder and rename it to the short name.
![image](https://github.com/oakwoodwolf/Sonic-World-Release-9/assets/12115201/b650d2a1-f926-4f10-8ef6-bb13022df025)
5. Compile the game. It should now show the character on the character select. It will be beside Infinite, with the bare basics, only the common skills.
![image](https://github.com/oakwoodwolf/Sonic-World-Release-9/assets/12115201/3f96e032-7f2c-441c-8a15-2c308b5fd1da)

# 2 - Moveset
At this point you have a character in, but they can only do basic movement, stomp, Spindash, bounce, and drift. Its no more special than a mod at this point, so now you need to give it moves.

You will need to go across various files depending on how heavily you're going to adjust it.

*  **Player_ActionHelpers.bb** - _for setting what skills a specific character has_
*  **Player_Actions.bb** - _for coding new skills or assigning character specific differences to existing ones._
*  **Player_Animation.bb** - _for assigning animations to the skills_
*  **Player_Management.bb** - _for editing skill properties, i.e. damage type_
*  **Game_Interface_IconDisplay.bb** - _for Control Tips_
*  **Game_Resources_Models.bb** - _for extracting the animations from the model to assign_

For the sake of this tutorial I'll show how I did Skill 2 (a clone of an existing skill) and Jump Action (A character-specific variant of an existing skill).
### 2.1 - Adding Existing Skills
1. Decide what you want! Play different characters in the game and find the abilities that best fit the character on an individual basis. Then, check **Player_ActionHelpers.bb** to see what their function names are called. For Trip, I'll be using Amy's Double Jump, Blaze's Fireball, and Tiara's Beam Attack. Also note how the initiation is a switch case.
2. Start with adding the existing skills to your character in **Player_ActionHelpers.bb.**
You can either add a new case in each section with CHAR_TRI

```
Case CHAR_TRI:
Player_Action_DoubleJump_Initiate(p)
```

or just add the CHAR_NAME

```
Case CHAR_CHA,CHAR_RAY,CHAR_AMY,CHAR_BAR,CHAR_WAV,CHAR_COM,CHAR_TRI:
    Player_Action_Throw_Initiate(p)
```
3. Test their functionality so far in-game. Some may already be working well, such as Double Jump, since it uses a common animation, while Action Throw requires a throw animation, punch for punching, etc.
To amend this you can either:
a. Change the animation for that specific character in **Player_Animation.bb** if it can use a common animation, or a more fitting animation already imported.
```
Case ACTION_GATLING:
Select p\Character
	Case CHAR_TIA: p\Animation\Animation = ANIMATION_THROW
	Case CHAR_TRI: p\Animation\Animation = ANIMATION_THROW2
	Default: p\Animation\Animation = ANIMATION_PUNCH3
End Select
```
b. import the appropriate animations from the b3d in **Game_Resources_Models.bb**:
```
Select char
Case CHAR_KNU,CHAR_ROU,CHAR_ESP,CHAR_MKN,CHAR_CHO,CHAR_TIK,CHAR_SHD,CHAR_EME,CHAR_GME,CHAR_COM, CHAR_TRI:
	ExtractAnimSeq(CharacterMesh,	a,	-1+a+17) : a=a+17	;ClimbIdle
	ExtractAnimSeq(CharacterMesh,	a,	-1+a+17) : a=a+17	;Climb
Default:
	ExtractAnimSeq(CharacterMesh,	0,	0)					;ClimbIdle
	ExtractAnimSeq(CharacterMesh,	0,	0)					;Climb
End Select
```
The comments at the end of the line tell you what animation is extracted and corresponds to the animations in PlayerAnimation, i.e ClimbIdle is extracted and imported as `ANIMATION_CLIMBIDLE`, and this is what you'd use.

4. For the fireball, little needs to be changed. Since we want it to be just like Blaze's, just copy any case for CHAR_BLA and add CHAR_TRI
![image](https://github.com/oakwoodwolf/Sonic-World-Release-9/assets/12115201/d475be70-3627-4279-8290-b6bb502e44c7)
Truncated version of the Update function for throw. In short, it chooses per-character the sound and projectile (Bomb) to throw
![image](https://github.com/oakwoodwolf/Sonic-World-Release-9/assets/12115201/f6689153-6fb1-4944-86bb-81099162b488)
Blaze uses BOMB_FLAME, feel free to change the type of bomb to any other type to see what combinations there are.
Some characters also have another throw skill, which is determined by throwtype, and usually uses `Object_Bomb_Create5`, spawning projectiles in a pentagonal radius.

***

The Bomb variants are as follows:
### List of Projectiles
* BOMB_BOX
* BOMB_BULLET
* BOMB_BULLET2
* BOMB_BULLET3
* BOMB_SPEAR 
* BOMB_SPEARWATER
* BOMB_BOOMERANG 
* BOMB_NOTE
* BOMB_BLOB
* BOMB_FLAME
* BOMB_PSYCHIC
* BOMB_ROCKET
* BOMB_TYPHOON
* BOMB_BUBBLES
* BOMB_PUNCH
* BOMB_MINION
* BOMB_GUM
* BOMB_ICE
* BOMB_SHOCK
* BOMB_CHEESE
* BOMB_FROGGY
* BOMB_HANDBLADE 
* BOMB_RING
* BOMB_HEART
* BOMB_FLOWER
* BOMB_BOMB
* BOMB_BLADE
* BOMB_SHOT
* BOMB_CURSE
* BOMB_DART
* BOMB_EXPLOSIVE 
* BOMB_BEAM
* BOMB_WIND
* BOMB_FIREBAL
* BOMB_BIGBOMB
* BOMB_KNIFE
* BOMB_HURRICANE 
* BOMB_TIRE
* BOMB_LEAF
* BOMB_ORB
* BOMB_GEAR
* BOMB_ROCK
* BOMB_JUSTICE
* BOMB_HOOKSHOT
* BOMB_CUBETRAIL 
* BOMB_BELLYFLOP 

***

5. If you set the cases correctly, Trip should now shoot a fireball. With this mod at the moment, it may be out of order, that is because we gotta add new functionality to an existing move.

### 2.2 - Adding Skill Variants.
Most skills in the game are just given unique tips but are technically the same action (Dummy Ring, Boomerang, Tire, Whirlwind and Sonic Wind are all one action with character and throwtype checks). You may have already noticed this in the previous section, but now we're going to make our own.

For this example we will add a special version of the double jump that does the following
* Damages enemies
* Can climb walls if it ends touching one.
#### Adding damage capability.
1. Check the values in its initiate script to see if it's to your liking. I changed nothing from `Player_Action_DoubleJump_Initiate` or `Player_Action_DoubleJump`. Most of the changes were elsewhere. This first part is where Player_Animation and Player_Management kicks in.
2. In the player management script you'll see a section with the comment `; Determine if attacking`. Add this to the end of the check, right before the first `Then`:
`Or (p\Character=CHAR_TRI And p\Action=ACTION_DOUBLEJUMP)`.
This means the double-jump ONLY attacks if the character is Trip.
3. Repeat this but with the section with the comment `; Determine if doing spin jump attack`. This will give it the same properties as a jump attack.
There's several sections commented appropriately for the property you want. The others not affected by this but are useful to know include:
* `; Determine if attacking strongly` - _use this instead of the regular attacking in most cases. Most skills fall under this category_.
* `; Determine if doing targeter attack` - _adding your action to this will make it have homing capabilities on the ground._
* `; Determine if doing targeter air attack` - _adding your action to this will make it have homing capabilities in the air._
* `; Determine if stomping` - _Only stomp and bounce uses this. if you want attacks to have similar properties, add it here. Only relevant in Rival battles._
After this, your double jump should be able to damage enemies. Be sure to double-check that the double-jump for other characters works as normal in case you overrode their properties.

#### Adding Climbing capability.
This one is tougher, as climbing checks are in several places. Adding specific capabilities to moves work as follows.
1. In Player_Management.bb, find the comment:
``; If the character's on the ground, apply deceleration based on the current slope, and
		; check if he has not enough speed to go further.``
This is where the climbing flag is located.
2. Add this to the if statement before the brackets close: `Or (p\Action=ACTION_DOUBLEJUMP and p\Character=CHAR_TRI)`
This will allow the flag to be active while Trip is in the double jump action.
3. In `Player_ActionHelpers.bb`, there is another Climb check in the `Player_Land` function. At the start of the if statement, add double jump like the image below.
4. Before the End If, add another else if for the double jump. Add a switch case or if statement to make it initiate climbing if you are Trip.
![image](https://github.com/oakwoodwolf/Sonic-World-Release-9/assets/12115201/793ba8aa-7224-40e3-853d-b3b2f212bf7d)
5._ Optionally, if you want to alter the climbing speed. Its value stored in `Player_Physics.bb` as CLIMB_SPEED. In the Player_Physics Function, you will see a switch case for actions, including climb. Simply, add another character specific switch to alter the speed value as you like._

After following all this, you got a character with a distinct Jump Action and a Skill 1! Skill 2 and Skill 3 can be added the same way, just alter the Player_ActionHelpers.bb for it. That's the hardest part done!

![ezgif com-optimize](https://github.com/oakwoodwolf/Sonic-World-Release-9/assets/12115201/d5875a26-46be-446e-8133-572223476166)

### 2.3 - Control Tips
At the moment, the control tips for all of the skills will be empty. They will need to be entered manually.
1. Go to the CONTROLTIPS array `Game_Interface_IconDisplay.bb`. The options are:
* `CONTROLTIPS$(TIP_JUMPA[CHAR_TRI])	= "Name" : TIP_HoldJUMPA[CHAR_TRI]=1` - Jump Action
* `CONTROLTIPS$(TIP_ShortJUMPA[CHAR_SON])	= "Jump dash, hom"` - Jump Action (Short)
* `CONTROLTIPS$(TIP_JUMPA2[CHAR_TRI])	= "Name" : TIP_HoldJUMPA[CHAR_TRI]=1` - Jump Action 2
* `CONTROLTIPS$(TIP_ShortJUMPA2[CHAR_SON])	= "Jump dash, hom"` - Jump Action 2 (Short)
* `CONTROLTIPS$(TIP_SKILL1[CHAR_EGG])	= "Aim / shoot" : TIP_HoldSKILL1[CHAR_EGG]=1` - Skill 1
* `CONTROLTIPS$(TIP_SKILL1AIR[CHAR_STO])	= "Slap"` - Air Skill 1
* `CONTROLTIPS$(TIP_SKILL2[CHAR_EGG])	= "Aim / shoot" : TIP_HoldSKILL1[CHAR_EGG]=1` - Skill 2
* `CONTROLTIPS$(TIP_SKILL2AIR[CHAR_STO])	= "Tire"` - Air Skill 2
* `CONTROLTIPS$(TIP_SKILL3[CHAR_EGG])	= "Laser" : TIP_HoldSKILL1[CHAR_EGG]=1` - Skill 3
* `CONTROLTIPS$(TIP_SKILL3AIR[CHAR_STO])	= "Kick"` - Air Skill 3

Short versions of names are optional, as well as any unused skill slots.
The second section determines whether the button prompt would ask you to hold the button
2. Add a new row for your character for each skill you want to have a name for.
![image](https://github.com/oakwoodwolf/Sonic-World-Release-9/assets/12115201/bc825266-f6f0-42ac-a8b5-b5413d6721bd)

3. If any of your abilities rely on timers, you will need to add your character to the case in Game_Interface_Stage.bb's 
```
Case CHAR_OME,CHAR_VEC,CHAR_TIA, CHAR_TRI:
					If p\ShootCooldownTimer>0 Then
						Game\Interface\ShowCaution1Timer=0.01*secs#
						DrawBetterNumber(p\ShootCooldownTimer/secs#, GAME_WINDOW_W-73*GAME_WINDOW_SCALE#, (66+36*i)*GAME_WINDOW_SCALE#, 0, 1)
					EndIf
```
## 3 - Misc
All the important parts are done, the other parts can come.
### 3.1 - Voice
Thanks to setting up the shortname earlier, voices should already in. Just put the voice files in Voices/TRI or whatever your shortname is.
### 3.2 - Gallery
The same goes for Gallery Music, MenuGalleryTRI.ogg in this case will play at the gallery if set in the sounds folder.
Do note the gallery WILL crash, as the bio isn't set yet!
1. Go to the Interface/Text folder and open Text_Bios.xml.
2. in the list element, add a line like this: 
`<item no="45" text="Put your bio here"/>`
The item number refers to the characters constant/numerical id, and the text is the typical bio text.
### 3.3 - Character.xml stuff
Assuming you started out modding release 9, or using a mod as a starting point, you will notice various elements not yet included, such as step types, colours, and stats. This sub-section will cover those, based on which file you edit them in

####  Player.bb
This houses various flags of importance, if you want your character to use these, add your character to their switch case.

* **Player_HasSuperModel **is a function that determines who has a unique super AND hyper model. If you add your character to this it will look for models with the shortname with an `s` and `h` prefix. i.e `stri.b3d` and `htri.b3d` for Trip would be needed.
 
* **DeformCharacter_GetTheBoneEntities **is a function that lets you define special bones by name for a character model. This is usually used for jet bones in a lot of characters. If you look for bones that don't exist, the game will throw a Memory Access Violation.
* **DeformCharacter_DeleteTheBoneEntities **is a function you need to update if you edited the previous. Since you turn the bones into entities in the above function, they need to be manually freed to avoid memory leaks.
* **Player_UpdateBoneEntities** is the third bone entity function needed. This is where what you write the code for the entities you got. Usually this is enabling particles at a particular position on the character.

* **Player_IsARobot** is a function that tells the game if the character is robotic. Its only affect is breath bubbles do not appear if you are a robot underwater.

#### Player_Actionhelpers.bb

* **Player_CanLightDash**  and **Player_CanWallKick** - Determines if the character can do either of the respective actions.
#### Player_Animation.bb
A lot of frame-based effects are handled here, particularly in Player_Animate. 

* **;Step sound** - this comment points to a set of switch statements for sounds made during movement. Put your character into the most fitting case. It either plays step sounds, hover sounds or levitate sounds.

* **Player_PlayRandomStep** - this function controls the step sounds played. These can be normal, doll (Tails Doll), Swoosh (Skates), Water (Chaos), or Metal. Assign the ones you prefer onto your character.

* **;Climbing sound, ;Flying sound, ;Levitation/hovering sound, ;Gliding sound **- add your character to the desired sounds here. In Trip's case, I assigned a unique climbing sound for her.

* **;ruby cubes effect** - adds the special ruby cubes effect mods on the Infinite ori has.

#### Player_effects.bb
More general effects, such as chaos emeralds, trails and auras are here. Theres only a few things of note
* **Player_SuperAuraShouldFire** - a function that determines if the aura is reddish instead of yellow.
* **Create_Emerald.tEmerald** - creates the emerald mesh. Has a switch statement to determine whether to use the Sol or Chaos Emeralds. If you know how to add your own meshes, you could even make your own emerald mesh and see if it can be coloured or not by it.

#### Player_ExtraManagement.bb
* **;drowning** - jumping to this comment shows all of the drowning times. It defaults to 30 but you can enter anything. -1 = infinite breath.
* **Player_IsPowerChar** - a method that returns true if the character is a power type. This allows them to break metal boxes and also changes how teammates follow you.

#### Player_Management.bb
* **; Some skills performable anytime** - this is a set of skills that can be activated in almost any state, such as Gamma's aim. Add your character's skill here if you want this to be available

#### Player_Motion.bb
* **Player_Motion_PetPlacements** - This is only important if you want a follower like Cream and Big.
* **Player_FollowerHolding_ByFeet** - There's three methods to control how followers hold you in certain actions, whether it be like triangle dive, holding feet, or a latch. If your character has a flight or glide this may be useful.

#### Player_Physics.bb
This is where the speed, jump height and scale factor come in. you can add your character to the appropriate value of each.

#### Player_Voices.bb
* **Player_LoadJumpSounds** - While voices are automatically loaded, a nuanced detail often neglected is each character has a different pitch jump sound. Adding a case for your character can make it the same. This can be ignored as it has a default. `i` is the pitch of the normal jump sound, `h` is the pitch of the classic jump sound and `h` is for unique jump sounds.

#### Games_Resources_Texture_Info.bb
This script is mostly the colour values for every character. Add unique ones of your own to avoid pure black defaults.

#### Menu_Text.bb
These three arrays contain the name of the character in the game. It is important to have.
* **CharNames** - the first line of the Character select name
* **CharNames2** - the second line of the Character select name
* **SingleCharNames** - more casual character name.

The colours and name combine to make the gallery look like this.

![image](https://github.com/oakwoodwolf/Sonic-World-Release-9/assets/12115201/c03257eb-8b8c-4af2-83b6-6d9d5e105193)



### 3.4 - Rivals
The last vital thing to add is a set of pre-defined rivals, as if not set, rival missions may crash.
1. Go to the Player_ReturnChosenRival function in Player_Management.bb.
2. Add a case for CHAR_TRI with 4 possible rivals near the end before CHAR_TMH, like so:
```
	Case CHAR_TRI:
		Select(try)
	Case 1: Return CHAR_NAC
	Case 2: Return CHAR_AMY
	Case 3: Return CHAR_EGR
	Case 4: Return CHAR_EGW
	End Select

```
Now chosen rivals will no longer crash.

If you want your character to face Eggman Nega Instead of Eggman, add them to the `` function in `Objects_Enemies.bb`
![image](https://github.com/oakwoodwolf/Sonic-World-Release-9/assets/12115201/f6e398e7-b996-4955-bb83-f483d82fcac1)

### 3.5 - Icons
The last element needed now are character icons.
Unlike mods, official character icons are stored in a two texture atlas, one for lives (Heads.png), and one for character select portraits (Characters.png).
The Release 9 one is nearly full, only fitting one extra character. the plus fork edits this to have them double the height for futureproofing.
You will need a photo editor to move it to the right place, as they should be in the numerical order.

That's all! Hopefully this inspires some forks with new movesets or characters in the future.

![image](https://github.com/oakwoodwolf/Sonic-World-Release-9/assets/12115201/5abdeab4-b6fe-41f8-8b3f-a7d1fe5b07f1)

![image](https://github.com/oakwoodwolf/Sonic-World-Release-9/assets/12115201/e771b95d-ddc4-4aac-b910-d620c4337500)

