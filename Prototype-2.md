# Dodge
**Collect blue orbs and don't get hit!**

## Design Hypothesis
Dodge is a prototype for me to explore using Unity physics as a major part of the gameplay. Players will need to dodge different kinds of food rolling down from the ramp. Upon being hit, the player will be launched into the air. The platform is narrow, so there is a chance that players will fall into the abyss below.

There should be chaos, randomness, madness, something unexpected. The gameplay is completely driven by randomness.

### Tasks
- Building a playground
- Using Particle system
- Making prefabs
- Spawning objects
- Coding gameplay physics

### Features
- Simple, minimal environment
- Stylized models and particle effect
- Responsive physics
- Randomness

_Supposedly, there will be a progress bar indicating the health or time remaining to collect the next orb. The feature is not yet implemented._

## Questions
1. How long can you last on the platform? (The clock counter is on the top of the screen)
2. Did you encounter anything unexpected or surprising?
3. What do you feel about the difficulty?
4. What do you feel about the control?
5. Does this game remind you of other similar games?
6. Did you encounter any issue that affected the experience during your gameplay?
7. Do you have any suggection to make this game more engaging or challenging? Or is there any feature you would like to see?

## Playtest Notes
### Score
2 people lasted over 2 minutes. 4 people lasted half a minute. And One person lasted a minute. It looks like people who scored better lasted way longer too.

### Surprise
Most people found something unexpected. Some found the collision response from the food was a surprise. Some of them thought the giant food models were cute. One person felt the lighting in the scene was beautiful. And one among them was surprised by the sound effect played when they got hit by the food. During the live playtest, the player was obsessed with the hit sound.

### Difficulty
The 2 people who scored the best thought the game was very easy. The falling food didn’t affect them too much. Two felt it was perfect, and one thought it was challenging but enjoyable. One person thought the food was too aligned on the track next to each other, making it hard to dodge without jumping. The other one was confused by the collision response from the food, thinking it would be more devastating.

### Control
Everybody thought the control was responsive and smooth though one person suggested a different camera since first-person made it hard to see what was behind.

### A Similar Game
Some people didn’t think of a game. However, 3 people thought of Fall Guys. One person said Fruit Ninja, and the other one wrote Temple Run. 

### Issues
Not many people had any issue with the gameplay, but some people was confused by the objective, the number at the bottom of the screen, and “The End” message.

### Suggestions
There are many suggestions from playtesters:
1. Increase food accurate to hit the player
2. Introduce new mechanics such as consumable items, other objectives (other than collecting orbs), or new player actions (like dash) and increase the difficulty (faster pace) as the time goes
3. Implement more randomness for food spawning and speed
4. Put on some background music
5. Immerse players with a plot

## Reflection
Based on the scores playtesters provided, I guess people who understand the objective right away and collect the orb as asked would score better. I only provided 2 lines of objectives and 4 seconds for players before starting the game, and I didn’t detail any control scheme. So it might be the reason why the majority weren’t doing well. 

The stylized, giant food models did surprise people as I expected. The impact that comes from the food was also something I thought could be the highlight of the game. Lighting in the scene was something I experimented with but later discovered the number of lights was limited in Unity. I guess for future projects, I should probably avoid excessive real-time lighting.

Looking at the responses, I think I’ve achieved an appropriate entry difficulty. Some reflected they couldn’t jump over the food. It was actually intended. I tested the scenario in which you could jump high enough, but it eased the difficulty too much. As a result, I decided on a jump height that allowed players to jump and to be able to land on the food. But I guess some models are slightly bigger so it won’t always work. Therefore, I think I can implement a new jumping system which the duration of pressing the key can influence how high players can jump. 

After the 1st prototype, I tweaked the character controller so this time, it was almost perfect. About changing perspective, I think first-person has something other points of view don’t have, the impact. Food models are relatively smaller from a further point of view. Looking from first-person, objects are huge and impactful when it rolls past you. 

I knew my game had similar gameplay or look like another game, but I didn’t remember which one. I thought it could be interesting to see if anyone else would have played a game like this, so I asked the question. Nevertheless, I remembered a day after I finished the prototype that there was a level in Fall Guys resembling my gameplay, dodging giant food. Some people also agreed in their responses.

I intended to implement a health bar at the bottom of the screen, but I didn’t have time to do so. It displayed a number ranging from 100 to 0 instead. The implementation of the progress bar was actually quite simple which I later found out. It might resolve some of the confusion playtesters had. Alternatively, I could’ve added an icon beside it like a cross so that people would know the difference between the two numbers.

“The End” message was also something confusing. Does it mean the end of the game? Yes, but I should’ve said “Game Over,” but I have no idea why I didn’t. I suspected players wouldn’t understand that they had to collect the orb to stay alive right away, so I had this message to tell them the game was over if their health depleted instead of suddenly restarting the game, causing even more confusion. But I could’ve handled this part a little bit better.

I expected some kind of physics-related game-breaking bug would occur, but it seemed no one encountered any of them. I did have tons of playtesting myself, so any problem I had had been fixed. I guess the code is stable and the physics engine is too.

Playtesters all gave very constructive suggestions. I think all of them could make an appearance if I want to continue to work on this prototype. However, I don’t know how I should proceed from now on because I somewhat want to change the look of the game entirely. But I guess that’s a task for another day.

***
<h3 align="center"> Credits </h3>

    MODELS
    https://assetstore.unity.com/packages/3d/props/food/3d-props-adorable-foods-31249

    HDRI
    https://polyhaven.com/a/studio_small_08

