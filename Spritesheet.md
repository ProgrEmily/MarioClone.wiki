Sprites in MarioClone are stored as spritesheets in the .png format. Each spritesheet contains some amount of rows and columns of sprites and has a maximum resolution of 256x256 pixels.
Usually, a row will denote some separation or category, such as varying enemy types. Columns are simply progressions of sprites within that category, grouped by animation.

[image of part of enemy spritesheet, annotated with text]

## Exceptions
Sometimes, an entity's sprites may not fit into one row due to the 256x256 pixel limitation. In this case, the entity's category is allowed to extend to fill as many rows as possible, though this is usually not necessary.

![The growth animation does not fit in bounds](https://user-images.githubusercontent.com/58968230/168981215-5a4bdc97-cab5-40c7-9e11-da31a77bc979.png)  
![The growth animation now does fit in bounds](https://user-images.githubusercontent.com/58968230/168981814-ecc22fb3-3178-4e31-9092-85773f65ab73.png)
