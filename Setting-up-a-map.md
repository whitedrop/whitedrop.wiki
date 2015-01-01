## Creating default assets

Go or create folder `dist` in Whitedrop root folder (where there is `main.cpp`). Copy the folder `media` in Ogre SDK folder to `dist`. You should have something similar to this: 

```
whitedrop
  --build[_win32]
  --engine
  --parser
  --dist
    --media
      --volumeTerrain
      --meshes
      --materials
      --...
```
After generating the cmake project

 - If you're on windows run `mklink /J "path/to/dist" "path/to/build_win32/dist"`
 - If you're *nix run : 
    $ cd path/to/build/
    $ ln -s path/to/dist/

## Creating a map

The map.json can be located anywhere, but **its assets should be stored in `dist/media/`** and a subfolder (`meshes` if it's a mesh...). The `main.cpp` should be edited to read the right map file.

The map.json is a JSON file which contains some metadata and an array of entities. It should soon get deprecated. The lastest commit that fully works with this format is [17d9e7d7aa](https://github.com/whitedrop/whitedrop/tree/17d9e7d7aa214a43859870c8ce76cccb156bc4bb). Here is a basic example

```json
{
    "worldName": "Example",
    "worldVersion": "0.1.0",
    "entities": [{
         "posX": "0",
         "posY": "0",
         "posZ": "0",
         "dimX": "10",
         "dimY": "10",
         "dimZ": "10",
         "id": "0x2A",
         "mesh": "Cube.mesh"
     }]
}
```

