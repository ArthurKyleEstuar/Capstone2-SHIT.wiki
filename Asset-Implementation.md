# Sprites
## Sprite Requirements
1. Dimensions must be a power of 2 (1024x1024, 2048x512, 4096x4096, and so on)
2. Smaller objects such as furniture are to be placed in a spitesheet following rule 1
3. Spritesheet must contain objects within the area (Tavern stuff are in a tavernstuff spritesheet etc)
4. Naming conventions are a must. Short and Descriptive enough of what it is.

## Maps
1. Place raw file inside a folder within "Content/2DSideScroller/Sprites/Maps". All the tavern stuff go in the tavern folder and so on. If the folder doesnt exist, make one.
![]([Imgur](https://i.imgur.com/RHCpjtj.png))
2. Right click on the imported texture file and either create sprite or extract sprites (only if it is a spritesheet). Unreal will generate the files for you.
![]([img]https://i.imgur.com/MK6Fawj.png[/img])
3. Double click on the sprite file then set the material to MaskedLitSpriteMaterial. If it cannot be found, set view option to show Engine and Plugin Content.
[[(https://imgur.com/zAPP3Hv]]
4. Now drag the sprite into the world. Set its x-rotation from within the details panel of the selected sprite to -90 (The red rotation option)
[[https://imgur.com/fN9PGn9]]

## Character Sprites
1. Place raw file inside a folder within Place raw file inside a folder within "Content/2DSideScroller/Sprites/PlayerSprites" or "Content/2DSideScroller/Sprites/EnemySprites". 

2. Right click on the imported texture files and either create sprite or extract sprites (only if it is a spritesheet). Unreal will generate the files for you.
[[(https://imgur.com/MK6Fawj]]
3. 
