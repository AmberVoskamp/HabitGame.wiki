# How to add a new phase
There are currently three different types of phases:
* Phase 1 (The spike phase)
In this phase, there are spikes. These spikes are in one line and will move space by space. There will be an open space for the player to walk through. There are different difficulty levels. If you want to change how the spikes function, go here (coming soon).

<img width="426" height="240" alt="Phase1" src="https://github.com/user-attachments/assets/7139c24f-5bf3-40f3-9e6f-d739baea834f" />

* Phase 2 (The choice phase)
In this phase, the players' walking data is tracked. Here, they can choose to walk to the chest and do the minigame or go straight for the boss room doors. 

<img width="410" height="250" alt="image" src="https://github.com/user-attachments/assets/05e6a185-ff8a-48a5-9ea8-69db8b262aa7" />

* Phase 3 (Boss fight)
This will be the boss room where you fight the boss. They can do damage every round, and if the boss isn't dead, they will fight it again in the next round (with the boss's health staying what it was at the end of the last round).

<img width="426" height="240" alt="Phase3" src="https://github.com/user-attachments/assets/10e36505-e0d6-4eb5-9d42-2d394e9f444e" />

To add a new phase there are a few steps:

## Step 1: Create the room
As an example, I will use Phase 1, but these steps can be done with any phase. First, go to your project window then `Assets > Prefabs > Phases > Phase 1` and copy one of them. This gives us a nice starting base. 

<img width="388" height="265" alt="image" src="https://github.com/user-attachments/assets/e1b48f33-f5af-4b3f-8c8c-d1f37dfb5ab8" />

If you now double click the new phase you created you can see it in your Scene and Hierarchy. 

<img width="429" height="304" alt="image" src="https://github.com/user-attachments/assets/964300c4-8ecd-4e49-86a9-5464188a862d" />


***

## Step 2: Adjust the room
Now we can adjust the prefab to our needs! Lets first take a look at the Hierarchy and what is there. 
- StartRoom
> This contains the SpikesConveryor and spikeTutorial so this is mainly for the spikes in the room

- Grid
> These are the visuals and contain:
>-  Tilemap_Walls 
>> These are the outer walls, which make sure the player can't walk outside of the map so make sure it is all the way arround
>- Tilemap_Ground
>> This is the visual of the ground you walk on

- PlayerSpawnPoint
> This is where the player spawns in at the start of the game

- Exit
> This is where the player will exit this level 

Lets focus on the Grid as we first need to know what the scene is going to look like before we can adjust anything else. Lets open the Tile Palette by going to `Window > 2D > Tile Palette`. This should open the Tile Palette window.

<img width="371" height="407" alt="image" src="https://github.com/user-attachments/assets/c41d62db-d417-4330-a9f8-8c14c6f9e192" />
<img width="435" height="368" alt="image" src="https://github.com/user-attachments/assets/4de1e592-9206-4194-85df-f88752bf724e" />

By clicking on one of the tiles you can start drawing that tile in the Scene view. But because we have both the Walls and Ground in one grid it might put it on the wrong Tilemap. So you can do a few things, but the easiest would be to copy past the grid and delete walls in one and ground in the other. This way it will be a bit easier to select what you are working on. 

<img width="225" height="88" alt="image" src="https://github.com/user-attachments/assets/68d3960f-d422-450c-9726-9c7a17e46f62" />

You can also disable one of the two to really make sure you are working with the right one. I updated this level to have a blockade that the player has to walk around.

<img width="486" height="245" alt="image" src="https://github.com/user-attachments/assets/25c61fd4-c3c0-416f-a49a-85bbc96d51a5" />

Now I am just going to fill in the floor put the walls and ground back together. And the new level layout has been created!

<img width="390" height="270" alt="image" src="https://github.com/user-attachments/assets/e39fc031-a953-4402-b4a0-3398aa729a80" />

## Step 3: Entrance & exits
In this scene we have a PlayerSpawnpoint and a Exit. If you are working on a phase 2 you will have an entrance and an exit and phase 3 will only have an entrance. 

### PlayerSpawnpoint
These are only in the first phase the player will spawn in this location on load. This should be set in the Phase. You can place this object where ever you want in your scene. Make sure it is somewhere on the ground and not to close to the walls so they have some room to spawn.

<img width="380" height="344" alt="image" src="https://github.com/user-attachments/assets/a1706895-d564-4eb9-ac2b-d58576a7cbdf" />

### Exit
The exit object is where the player will move to the next phase. This happens when the player collides with the Box Collider 2D of the exit object. As child is has the visual so the player can see where the exit is. You can move this object somewhere in the scene. Make sure the player can walk there so they can collide with the exit. 

<img width="280" height="421" alt="image" src="https://github.com/user-attachments/assets/dfd1c21c-3987-44b8-b8bb-210d1862658d" />

### Entrance
An entrance looks a lot like a exit. But needs to be referenced in the Phase so when we go to that phase we know where the entrance is.

<img width="557" height="397" alt="image" src="https://github.com/user-attachments/assets/d57d1208-565c-44e9-b24f-8e9aebe9e82f" />

## Step 4: Phase specific set-up
Now that we have the basic phase set-up you can do some phase specific set-up.

### Phase 1
We are already pretty far with phase one the only thing we need to adjust is the Spike Conveyor. 
[How to adjust the spike conveyor](https://github.com/AmberVoskamp/HabitGame/wiki/How-to-adjust-the-Spikes-Conveyor)

### Phase 2
If you are making a new Phase 2, you can move the MinigameOpen object to another location if needed. This phase also has an object called WalkData. This records the walking data of the player from entrance to exit. 
If you want to know more about walking data: (link to page about walking data)

### Phase 3
This last phase will be a boss room, so you will need to add or adjust the boss. Here is a page specific to the boss: How to create a boss.

## Step 5: Adding the new phase into the phase cycle
Now when you go and play your game you will find that your phase won't show up. This is because it isn't in the PhaseData yet.

<img width="394" height="326" alt="image" src="https://github.com/user-attachments/assets/422501e8-cf8a-4eef-911a-2ea114560507" />

The PhaseData is where we collect all the phases we wan't to use. Phase 1 and 3 have a list where you can add a new phase. Phase 2 only has one possible phase as this will always be the same.

For phase 1 the phase will be randomly picked so it could be any of the phases that are in the list.

For phase 3 it will in in order. The Element 0 will be the first boss the player fights and if that one is done it will go to Element 1 ect...

When you add your phase you should put your newly created prefab in the Phase and adjust the Phase Time to how long it would take a player to finish that phase. 

<img width="394" height="326" alt="image" src="https://github.com/user-attachments/assets/f5cb7a49-3742-4148-8dd3-9dc29a12c7c7" />
