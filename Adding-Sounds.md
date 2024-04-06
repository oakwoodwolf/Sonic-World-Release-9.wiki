To add sound files, to the code you can follow this design pattern.
## Location
Sonic World puts all of its sounds in one Sounds folder at the root directory.
## Adding new Sounds
1. Declare the sound in `Game_Resources_Sounds_Info.bb`

![image](https://github.com/oakwoodwolf/Sonic-World-Release-9/assets/12115201/c9b123c9-093e-48d5-a646-cb06a17f4a2b)

The cm is used for iteration of all the sounds.
2. To assign the sound, introduce it in the `LoadSmartSound()` method in the `Game_Resources_Sounds.bb`

![image](https://github.com/oakwoodwolf/Sonic-World-Release-9/assets/12115201/f8e3a9d3-e0db-4bbe-880e-34b92f2069ae)

 LoadGoodSound is used as it is a method that plays the sound in 3D or 2D depending on if 3D sound is enabled, and respects the volume options.
 The number `3` is used for any sounds affected by 3D sounds. 2D sounds use `1`.

3. To use this sound in a function, you call it as follows `EmitSmartSound(Sound_InstaShield,p\Objects\Entity)`
EmitSmartSound emits a sound at a certain position. In this case it plays the Instashield sound at the player's position.

## Sound Channels
![image](https://github.com/oakwoodwolf/Sonic-World-Release-9/assets/12115201/52627ff4-b7b4-4139-aa7a-b3a5f0d494b2)

You can assign sounds to fields, or channels, for more control on the sound, and to have sounds support looping and playing over other sounds.
1. Add a field for your channel in the relevant area. This is a player channel so it'll be in the player type.
2. Load a sound into the channel by making it equal to EmitSmartSound like follows:
`p\Channel_Stomp = EmitSmartSound(Sound_Stomp,p\Objects\Entity)`
3. Add the channel to the PauseAllChannels and ResumeAllChannels function in `Stage_Exit.bb`

![image](https://github.com/oakwoodwolf/Sonic-World-Release-9/assets/12115201/5225f955-c7a6-4c10-a931-79ae1a85e5ec)

![image](https://github.com/oakwoodwolf/Sonic-World-Release-9/assets/12115201/d0ca70ea-8e5a-4c49-b27b-5bcdea691744)

Following all these steps a working sound should be in-game!