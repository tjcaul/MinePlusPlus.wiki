# Early Development
## Concept
> I originally thought up the idea of the game in February or March of 2020. So I wrote an extensive list of every function I planned to implement, including the parameters and return types, and added descriptions. At that point, I had most of the block functions (`set`, `get`, `mine`, `place`, `isWater`, `isLava`, `isAir`, and `isTouching`), a few world functions (`save`, `load`, `generate`, and `update`), and player functions (`move`, `walk`, `damage`, and `kill`) figured out. 
> 
> At that point in time, I was using a slightly broken install of elementary OS that lacked the correct Wi-Fi driver for my ancient computer, and would often crash, causing changes to the document to be reverted. I turned my focus to finding a better operating system, and then a new computer, and so I lost focus on my game idea.

## Planning
> Between then and about July, I worked on making a list of blocks and items that would need to be in the game, and their respective IDs. I also created bit maps in a pixel art editor.
>
> I was simultaneously doing extensive research online into some of the C++ concepts I didn’t fully understand, like pointers, references, dynamic memory allocation, and the conditional operator (`?:`).

## Beginning Development
> In early August, I actually created the original sketch. I created all the files I expected to need in advance (`block.h/.cpp`, `ids.h`, `world.h/.cpp`, `player.h/.cpp`, `mob.h/.cpp`), and created classes with all the function prototypes. 

## Before GitHub
> In August and September, I worked on adding basic functions and setting up a structure for the code. I set up memory systems for blocks and items, rendering, button support, and world generation and saving. 

## Going Public
> While in the midst of fixing a serious bug in world saving and loading, I decided to create a repository on GitHub earlier than planned. I had planned to make the project public after the release of `v0.1.0`, but the benefits of having my code safe on a server as opposed to on my personal (potentially corruptible) hard drive, and being able to document my changes, convinced me to go public. And so, on October 14, 2020, Mine++ joined the countless other projects hosted on GitHub.

## Anniversary
> In December and January, I paused development and turned my attention to conceptualizing some new ideas. I scribbled diagrams of the storage system and how the player’s sight line would be calculated on scraps of paper. I also read up on even more advanced C++ concepts. But I didn’t commit even once in those two months.
>
> In February / March, the anniversary of the idea, I went back to writing code. I optimized and refactored things on both my home computer and my phone, hence all the small commits in that month. I completely redesigned the communication system to closely match the C++ standard library’s `iostream` class, and saved hundreds of bytes of precious memory.
>
> I also created the whole suite of update functions to make worlds dynamic.

## Storage Refactoring
> After an unproductive April, I began work on the storage update in early May. I had been dreading starting such a large task.
>
> Throughout May and June, I continued to work, but rarely committed to GitHub. I had to ask the Arduino forum for help *twice*.


> Since then, I’ve been working on releasing `v0.1.0`, so the game can *really* be worthy of someone else’s attention.

> -- Fluzzlesnuff