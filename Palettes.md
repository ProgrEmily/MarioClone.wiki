## Overview
In the game's filesystem, every sprite is stored in greyscale. When the program is rendering sprites, it is given a collection of 4-colour palettes, and told which palette to use. The four colours used on the original sprite - white, light grey, dark grey, and black - will then be replaced by these four colours, in that order.

<div align="center">
    <img src="https://user-images.githubusercontent.com/58968230/169225124-46438d41-5b0a-4b1f-8a54-42f1b74669cb.png" alt="Greyscale player sprites">
    <img src="https://user-images.githubusercontent.com/58968230/169225835-cefba549-061c-49a3-b071-a80b5c570102.png" alt="Two colour palettes">
    <img src="https://user-images.githubusercontent.com/58968230/169225437-02be4593-eb2b-4b1a-9627-bc0f578e7b04.png" alt="Coloured player sprites">
</div>

This technique results in considerable space and memory savings - instead of having to work with 10 spritesheets, all of which only differ by colour, we can have 1 spritesheet that we recolour when needed.

## Indexing
The way the program chooses a palette to impose on the sprite is very simple, as each palette is 4 colours. Because of this, it's possible to use a single number index to select a palette from data - the program will simply multiply that number by 4, and skip that many entries before reading the four colours selected. For example, if our RGBA palettes looked like this in hex...  
`FFFFFFFF ADADADFF 666666FF 000000FF`  
`00000000 B53120FF EA9E22FF 6B6D00FF`  
`00000000 FFFFFFFF EA9E22FF 388700FF`  
`00000000 F7D8A5FF EA9E22FF B53120FF`  
  
...then choosing palette 2 would result in:  
`00000000 FFFFFFFF EA9E22FF 388700FF`  
