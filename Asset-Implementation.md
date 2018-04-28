# Sprites
## Sprite Requirements
1. Dimensions must be a power of 2 (1024x1024, 2048x512, 4096x4096, and so on)
2. Smaller objects such as furniture are to be placed in a spitesheet following rule 1
3. Spritesheet must contain objects within the area (Tavern stuff are in a tavernstuff spritesheet etc)
4. Naming conventions are a must. Short and Descriptive enough of what it is.

## Maps
1. Place raw file inside a folder within "Content/2DSideScroller/Sprites/Maps". All the tavern stuff go in the tavern folder and so on. If the folder doesnt exist, make one.
![](https://drive.google.com/file/d/1taKOuwYbAoVdF70hMot4JwHylTh0Baab/view?usp=sharing)
2. Right click on the imported texture file and either create sprite or extract sprites (only if it is a spritesheet). Unreal will generate the files for you.
![](https://drive.google.com/file/d/158A67tXmgTUmuRtDzBe9wIn4EXJauerF/view?usp=sharing)
3. Double click on the sprite file then set the material to MaskedLitSpriteMaterial. If it cannot be found, set view option to show Engine and Plugin Content.
![](https://drive.google.com/file/d/1TrUSSh5cW8v_FWi1woUMT7997FlXWRSt/view?usp=sharing)
4. Now drag the sprite into the world. Set its x-rotation from within the details panel of the selected sprite to -90 (The red rotation option)
![](https://drive.google.com/file/d/1cUHU8-qOhrHv0xX0xLCHHSO0xcEqJY1f/view?usp=sharing)

