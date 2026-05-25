To create a new boss you will need a phase 3 room. If you coppied another phase 3 everything should be in there so we can jump into editing the boss. If you created the phase yourself you can use the boss prefab as your boss.

<img width="478" height="256" alt="image" src="https://github.com/user-attachments/assets/f6805b0d-da1f-4e44-8f8b-d59150c7abbb" />
 
This is how my room looks now! 

# Update the visuals
Let's update the boss visuals! In `Boss -> BossSprite` you can find the sprite renderer where you can change the sprite of the boss. You also have the animator here, which can be used to add animations to the boss, like for the dummy (boss 1). 
<img width="840" height="482" alt="image" src="https://github.com/user-attachments/assets/1ee785ba-131f-455a-bee9-68f6b1f9ddc4" />

Now let's update the projectile Sprite! I set it to active and moved it so it is visible. You can update the sprite or change the color of the current sprite. I chose to make it very red as it fits the room. Now I will disable the projectile again (and put it back to 0,0,0).

<img width="304" height="158" alt="image" src="https://github.com/user-attachments/assets/b76201ad-da84-4e5d-a17f-c212f1236cf1" />
<img width="302" height="141" alt="image" src="https://github.com/user-attachments/assets/5b2389a4-f026-4ec2-8920-b7df6982f641" />

# Update the settings
Now we can update some of the boss settings. Most important is the boss's **Health Amount**. This will be the health the boss starts with. You can also adjust the damage time which is the time they take damage and you can't hit them again. They will also become the _Take Damage Color_.
<img width="362" height="256" alt="image" src="https://github.com/user-attachments/assets/5a4da8f0-f616-462a-a849-b2618522faa5" />

## Boss attack pattern
Every boss has an attack pattern. The attack pattern can change depending on how much health the boss hass. So if they have lower health, the pattern can change. 
The pattern needs an `Attack` and a `Time before next attack`. The time will wait after that attack and then move to the next attack in the list. The current existing attacks are:

1. **Straight shot** <br>
This is the most basic attack form, where it will shoot a projectile at the current player's location. So the player has until the projectile gets there to move out of the way.

2. **Circle Attack** <br>
This shoots the Projectiles in a circle. You can set how many projectiles by the `Circle Projectiles Count`, and you can also change the `Radius` value.

<img width="361" height="442" alt="image" src="https://github.com/user-attachments/assets/ee21fd84-ea57-4245-b127-992974508f3b" />

With this, you can make a lot of different attack patterns. But if you want a different attack like:
- Having the boss move 
- Bouncing 

You will have to create a script for this, derived from `BossAttack.cs`. 
