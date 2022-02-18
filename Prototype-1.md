# Basic Gordon Freeman Experience
This is just a test run.

## Design Hypothesis
Can I use the same method in Godot to build a similar FPS with a trigger system?
- Implementing multiple cameras
- Importing 3D models & textures (The trees and crowbar are made by me)
- Using texture images for materials
- Using assets from Unity Asset Store
- Adding SFX, HDRI, and post-processing

## Questions
1. Does the FPS controller feel good? Such as walking, jumping, falling, looking etc.
2. Do you prefer pressing a key to pick up items or not?
3. How do you find the environment?
4. Did you feel like Gordon Freeman for a second?

## Playtest Notes
### Question 1
Most testers didn’t have any problem with the controller. A few found the mouse sensitivity too high. The infinite jump issue was not discovered until the live playtest.
### Question 2
The responses are mixed. Some prefer pressing a key, and some is fine with what the game is doing right now. And some think it depends on the context or the type of the item.
### Question 3
The environment received very positive feedback. Most playtesters agreed all the props in the scene fit together and resemble a survival-horror / ominous ambience. Some thought it was realistic. The navigation is not a problem for anyone.
### Question 4
Unfortunately, no one has ever played Half Life, Half Life 2, or Black Mesa. This question couldn’t be answered. 

## Reflection
The controller is the most significant component, so it’s fitting to nail the control from the start. The mouse sensitivity problem can be solved by implementing a slider control in the game. The infinite jump issue is resolved by making the controller do ground check. The other aspect will be improved in Prototype 2.

This is just a questionnaire for the future project. I didn't have enough time to find a better way to implement raycast, but I wanted to see what other people think. Ideally, I’d implement press to pick up.

Everyone has given positive feedback on the environment and props. The implementation of HDRI and post-processing are proven to be beneficial. I’ve also found a better importing workflow. 

Surprisingly, no playtester has played any Half Life game. Some aspects in the prototype are inspired by the HL games. The music is also straight from HL 1. 

The workflow in Unity is really different from Godot, such as shading, sound handling, event handling, and object creation. Though I did achieve a similar FPS with working a trigger system, there is still some aspects that are easier to do in Godot compared to Unity.

***
<h3 align="center"> Credits </h3>

    SFX
    https://www.youtube.com/watch?v=EUKcAo8AriM
