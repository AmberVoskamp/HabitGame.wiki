Let's adjust the Spikes Conveyor to your liking! 

# Placing the spikes
This part is a continuation of the [How to add a new phase](https://github.com/AmberVoskamp/HabitGame/wiki/How-to-add-a-new-phase) page. Make sure you followed the _How to add a new phase_ to the end before adjusting the spikes (also do step 5). 
To test whether the spikes are set correctly, we will adjust the PhaseData. We only want the current phase we are working on in the Phase 1 list. This will make sure we only get our new phase 1 every time we start playing. 

<img width="387" height="228" alt="image" src="https://github.com/user-attachments/assets/30921dda-ab10-45c6-a63c-f1736cdcb34d" />

This is how the scene will look in play mode

<img width="382" height="589" alt="image" src="https://github.com/user-attachments/assets/406205dc-7ef8-44bf-b108-84bbcfe25a41" />

This will already work the way we want. But what if we wanted two spike conveyors to give the player a bit of breathing room before they hit the wall. 
So the current spike conveyor will be the top one near the exit lets adjust this!

There are two values in the spikes conveyor you will need to adjust the size of the spike conveyor:
- Spikes in row
> The spikes that show up horizontally
- Spikes rows
> The number of rows that will be created vertically

For this change, I counted that it will be about 15 spike rows for the top part. Going into play mode, it now looks like this.

<img width="406" height="460" alt="image" src="https://github.com/user-attachments/assets/c7757b39-41f0-4c7c-b11b-608c6bf0cdc5" />

Now I am going to copy this spike conveyor and move it down so it will be flush with the wall. I also made this one 20 spike rows because it has a bit more space.
The result would look something like this:

<img width="321" height="735" alt="image" src="https://github.com/user-attachments/assets/a0710a6d-d4e3-404a-92a1-e3aefda0ba46" />

# Adjusting the conveyor settings
The spike conveyor has a few settings to change how and when the spikes show up. We already went over the "Spikes in row" and "Spikes rows" so we will skip them here.

The first settings are the time settings, this controls when the spike will be up and when it will go down. 

- Spike move next time
> This is the time in seconds that the conveyor waits before the next spike goes up
- Spikes up seconds
> This is the time a spike will stay up before going down 

Then we have the difficulty settings. These go from 0 - 4, with zero being the easiest. This way, we can make it a bit more difficult for players who are good at this. 
In each difficulty setting are:
- Open Space
> This is how many spikes are being kept down for each row. 
- Spawn every row
> This says how many rows are between the spike rows

These are all the settings that can be used to adjust the spike conveyor.

If you want to update the damage the spikes do, that is now in the Peak prefab in the spikes script. Here you find a value called Damage

# Updating the spike images
When you want to update the spike image, you can find the sprite renderer in the Peak prefab. Here you can find the Spikes script, where you can set the up and down sprite for the spikes. 

Back in the spikes conveyor you can see the Spawn Rows Y Distance which is the distance it will put between every spike (in this case peak) as the peaks are 16 pixel in width the distance is set to -0.16. So when you update the image to a different size you should adjust this accordingly.

<img width="16" height="16" alt="peaks_1" src="https://github.com/user-attachments/assets/bea7ed78-0ee8-47c2-b608-54d531700286" />



