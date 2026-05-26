This project contains audio. Here you can find out how you can change the audio of the game.

# Add new audio in the project
If you have an audio file you want to add to the project, you can do this in the **Project** tab `Assets > Audio`. Here you will find the background music and the UI and SFX folders. The UI folder is for the UI audio effects and the SFX folder is for small audio fragments like footsteps and a chest opening.
You can drag your new audio file to the right place and then use it in the project.

> Supported audio file types: .aif .wav .mp3 .ogg

# Background music
There are two scenes with background music. Let's start with the **HomeScreen** scene, where you can find the `Audio Source` in the hierarchy. 

<img width="557" height="364" alt="image" src="https://github.com/user-attachments/assets/25460662-4fb0-4515-99d5-0bc26d0a6d20" />

Here you can change the Audio Resource to your new audio.
> ⚠️ NOTE: The audio loops, so make sure the new audio is loopable

For the **Gamescene**, it is mostly the same, but we now have two `Audio Sources`. One is the normal background sound, and the other is special for the boss battle. 
<img width="320" height="285" alt="image" src="https://github.com/user-attachments/assets/75ef74d2-5104-420c-9e2d-1eb741746aa2" />

You can replace this by clicking on the one you want to change and then setting the new background music in `Audio Resource`.

# Player Audio
The player prefab also contains some audio, you can change this by changing the `Audio Resource` to the new one you want.  
- Walking (the walking sound of the playher this will play whenever they are walking)
- Damage (this sound will play everytime they take damage)
- Attack (this sound will play when the player attacks)
<img width="365" height="315" alt="image" src="https://github.com/user-attachments/assets/7c179be5-9e63-42c4-a40f-8bc585fd5ab2" />

# Boss Audio
The Boss prefab contains the following audio:
- Dead (the sound that will play when the boss dies)
- Damage (the sound that will play when the boss takes damage)

<img width="510" height="370" alt="image" src="https://github.com/user-attachments/assets/33c953ae-dce7-4895-8c14-30d26ec962f9" />

For the boss, we also have a spawn attack sound, but it is not on the boss, but on the Projectile. Open the Attack prefab to find the audio that plays when it spawns.

<img width="515" height="202" alt="image" src="https://github.com/user-attachments/assets/e3e6372c-6bf7-41f4-abab-9ea67bf2093a" />
 
# Minigame audio
Back in the **Gamescene**, you can find the minigame in `Canvas > MinigamePopup`. This has the following audio:
- ChestOpen (The sound that plays when the minigame is opened)
- ChestClose (The sound that plays when the minigame is closed)
- TapHit (The sound that plays when you tap at the right time)
- TapMiss (The sound that plays when you tap at the wrong time)
- Complete (The sound that plays when you completed the minigame succesfully)
<img width="512" height="331" alt="image" src="https://github.com/user-attachments/assets/42dce876-a1bd-4108-bcfb-2882b3ad37f1" />

# Door audio
In phase two, we have some door audio. You can find this on the door object. This is the sound that plays when the doors open.

<img width="557" height="396" alt="image" src="https://github.com/user-attachments/assets/1a8dbcfc-761b-428e-9aa5-c94572db5930" />


***
This is all the audio currently in the project.
