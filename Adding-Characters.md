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

4. For the fireball, little needs to be changed