## Overview
Sprites in MarioClone are stored as spritesheets in the .png format. Each spritesheet contains some amount of rows and columns of sprites and has a maximum resolution of 256x256 pixels. This has to do with how the program chooses a sprite from the sheet, explained later under indexing.
Usually, a row will denote some separation or category, such as varying enemy types. Columns are simply progressions of sprites within that category, grouped by animation.  
  
![image](https://user-images.githubusercontent.com/58968230/169215134-ac21e667-d567-4046-b91a-cc2555d3b244.png)

## Exceptions
Sometimes, an entity's sprites may not fit into one row due to the 256x256 pixel limitation. In this case, the entity's category is allowed to extend to fill as many rows as possible, though this is usually not necessary.

![The growth animation does not fit in bounds](https://user-images.githubusercontent.com/58968230/168981215-5a4bdc97-cab5-40c7-9e11-da31a77bc979.png)  
![The growth animation now fits in bounds](https://user-images.githubusercontent.com/58968230/168981814-ecc22fb3-3178-4e31-9092-85773f65ab73.png)

## Indexing
To choose a sprite to render, the program needs to know where that sprite is on a given sheet, and how big it is. In this implementation, the program uses four 8-bit numbers to produce a sprite, two for location and two for dimensions. Indexing in such a way allows for versatile sprite loading while using very few resources.  
One limitation to this approach is that, as mentioned above, spritesheets cannot exceed 256 pixels in length or width. Given that this project uses sprites originally intended to be stored on very small amounts of memory, this limitation is acceptable.  
  
### Other Solutions
Another potential approach that was considered but ultimately discarded was giving each sprite an index - a method that would actually fit the title given to it here. This method is more efficient than the current model, as one need only give the dimensions once. The program can then turn an index number into a position on the sheet, and thus a sprite.  
This method works great for spritesheets in which every sprite is the same size, such as in most tilemaps, but in the spritesheets shown thus far, this approach can't work. In the enemy spritesheet, for example, some enemies are 16x16 pixels, some that are 16x24, and one that's a whole 32x32. Since this approach doesn't allow for diverse sizes, we would have to come up with some sort of compromise. A few potential solutions include:  
- making every sprite 32x32 pixels large, meaning we could fit a maximum of 64 enemy sprites on a sheet (doable, but not ideal), and would require further manipulation of the sprites to cut out the unused, unnecessary parts.  
- making every sprite 16x16, and constructing the other sprites out of smaller sub-sprites, which somewhat defeats the ease-of-use benefits of indexing in the first place.  
- adding borderlines between sprites, which aside from looking clunky on a sheet, also reduces the available space for sprites.  
  
Every solution presented here has some drawback that the benefits of such a system don't justify - especially considering that once placed into memory, these sprites will be contained in easily accessible objects regardless of what method was used to instantiate them.

## Animation
Another consequence of this approach is that animation is exceptionally easy to represent. An animation file in this framework consists of initial information, such as the default frame-rate and other relevant information, followed by the "indexes" of the sprites used in the animation. For example, the player's run animation at 10fps could be represented as:  
`10 ... |16 0 16 16| |32 0 16 16| |48 0 16 16| |64 0 16 16|`  
or, in binary:  
`00001010 ... |00010000 00000000 00010000 00010000|00100000 00000000 00010000 00010000|00110000 00000000 00010000 00010000|01000000 00000000 00010000 00010000`  
  
Since these values are simply coordinates on the spritesheet that they originate from, it also encourages optimised rendering, sending the GPU the whole spritesheet at once, rather than multiple disconnected images.