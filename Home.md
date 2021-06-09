# Welcome to Christian Rietbergen's AdvancedTools wiki!


## Intro
In this project I will be comparing FPS during collisions of a variable amount of objects using mesh colliders, in both Unity and Unreal using VR,
to determine which is the best optimized for a physics-based VR game. I used an Oculus Quest 2 with an Oculus Link Cable as a testing device. 

I used 3 models: A cube, a sphere, and a monkey head. All 3 of these are basic shapes from within Blender and immediately exported as an FBX file without any edits. 

I originally set out to make 3 tests, one with a 10x10x10 grid, one with 20x20x20, one with 50x50x50. Sadly, my hardware was nowhere near strong enough to actually run that last scenario, so it has since been amended to make an 15x15x15 test instead, as the 20x20x20 was already pushing my hardware to the point of being unable to reach a "playable" FPS. 

I used Mesh colliders on all of these. Unity does provide more optimized colliders in Box colliders and Sphere colliders, but I opted against using these as it would make these tests more of a "which collider is more optimized" kind of test. 

## Methods

Within this project are both setups used for these tests. 

Within unity, a single scene was made with an Editor script that can spawn the testcases based on the Input and an FPS counter that logs the FPS to the console at the interval set in the script fields. 

Within Unreal, I was unable to replicate this convenient functionality due to a lack of familiarity and experience. As such I had to resort to manually setting up the test scenes and manually writing the input of the developer tools' FPS tracker. This proved to be a boon however, as the FPS counter had a minimum of 8.0 fps and doesn't log any amount below that, even when it doesn't reach that high FPS. As such, I manually counted the frames per second, which was fairly easy as I was already counting the seconds to record the FPS at the same intervals as the Unity tests. 

## Expectations

I expected to see similar FPS, and I expected to see some kind of background optimization in both engines, of two varieties. I expect an optimization with the shape types for the colliders, like the box- and sphere colliders that Unity already has. And I expected to see some sort of "activity culling" optimization, where objects that have barely moved or stopped motion completely de-activated to improve performance. I expect the cubes to stabilize first, then I expect the monkey head shapes to stabilize second as they're likely to lock each other into place, and then I expect spheres to roll for the longest and stabilize last, unless there is an optimized collider for it. 

## Results

![The results of the 10x10x10 test cases](https://github.com/ChrisRietbergen/AdvancedTools/blob/main/Results10.png)

In the first chart there is already an abundantly clear distinction between Unity cases and Unreal cases. With the 10x10x10 format, Unity shows extremely consistent FPS with every model, at a level that is considered well above playable levels, as 60 would be playable and it is consistently above 70 FPS in the Unity cases. 

Meanwhile Unreal appears to have a slow start, with varying levels of recovery. The Cube model seems to do fairly well as it stabilizes into towers fairly quickly, and it only moves slightly after. The sphere models take longer to stabilize but, since they are fairly low poly spheres, they stabilized too. The Monkey heads on the other hand, take very slow to stabilize and were already lower FPS on average even during the stable moments. 

![The results of the 15x15x15 test cases](https://github.com/ChrisRietbergen/AdvancedTools/blob/main/Results15.png)

In the second chart we'll see some more interesting results. In fact, it's the exact results I wanted to see. 

In the Unity cases, we have some fun results. I expected the cubes to stabilize first, but they actually stabilized the last of the 3 models. This is due to the additive force of the extra blocks to cause the towers to collapse, making them in motion longer than in the former test. The other shapes surprisingly stabilized faster. Every model also showed itself to reach the expected, formerly consistent 70 FPS at some point when collisions were at a minimum. Spheres reached this as soon as 20 seconds into the test, only to dip down 20 seconds later once some collisions seemingly caused more objects to move again. The minimum FPS seemed to be around 40 FPS too, which was notably higher than Unreal managed to reach even during the previous, less stressful test. 

In Unreal, I am glad to see a similar phenomenon, at least. In fact, it is closer to my expectations, seeing how the cube stabilized first, then the sphere, then the monkey. The cubes and the spheres stabilized by 30 seconds, and the monkey models around 50 seconds. The monkeys are noticeably lower FPS than the other two models, though. And overall Unreal seems to have consistently lower FPS when compared to Unity. In fact, I went into the settings to see if there were any FPS-related settings to adjust, but the target FPS was higher than the FPS that was being reached already, at 35. 

![The results of the 20x20x20 test cases](https://github.com/ChrisRietbergen/AdvancedTools/blob/main/Results20.png)

Lastly, the 20x20x20 charts show even more desired results, though we're reaching the limitations of my hardware as well. 

In Unity, the cubes do not stabilize within 2 minutes of playtime and stay at ~2 FPS for most of the project. The sphere and the monkey however, both stabilize and stay above 20 FPS within 45 seconds of the project. Spheres seem to excel again, despite not using the dedicated sphere collider. The monkey stabilizes slower but still performs better than the cube despite the slow start. 

Meanwhile, Unreal does seem to have better logic for cube-shaped mesh colliders, as it reached stable FPS within 35 seconds. The Sphere collider reaches it in 45 seconds, and the monkey in 90 seconds. But while every model manages to stabilize, the sphere and the monkey take almost perfectly twice as long to stabilize as opposed to Unity. And none of them reach above 9 FPS at any point. 

## Conclusion

From these tests there is really only one verdict possible with the given data. Unity is the better option for a physics-based VR game, provided you don't put 8000 cubes in it. Jokes aside, the sheer quantity does noticeably affect the performance of both, but in the lower quantity tests Unity excels by quite a large margin. Seeing as VR games tend to favour more complex shapes than simple cubes, Unity has displayed a noticeable advantage in terms of performance, and this wasn't even using the optimized cube colliders that Unity provides, which I expect to make for an even better performance.

There is however a possible explanation for Unreal's noticeably poor performance, and that would be a poor editor optimization. These projects were ran in editor mode, meaning that all dependencies and such were loaded in. Perhaps a proper build could possibly yield different results. 

These are two options for extra pursuits should any future students wish to pass this course, comparing collider optimizations and build optimizations vs play-in-editor optimizations. 