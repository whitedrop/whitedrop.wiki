![Chart](http://i.imgur.com/ExwztWi.png)

 1. **WhitedropEngine**. Main class of the engine which extends OGRE listeners. It contains a **World** whic represents... the world
 2. **Chunk**. The World is divided into smaller parts called chunks. 
 3. **Entity**. each chunk contains a `vector` of Entity which are updated when the chunk is update. each entity contains it size its position and its rotation.
 4. **ObjectData**. Each entity has several ObjectData attached to a LOD. Each ObjectData contains a mesh name and a material (for a LOD) as well as an optional rotation. For instance a Tree entity will have an ObjectData  with an high-polygon mesh and a high-res texture in the material for LOD 10 to 8 and from LOD 7 to 0 a low-poly mesh and low-res texture ObjectData.
 5. The Entity selects the ObjectData corresponding to the Chunk's LOD and update the Ogre::Entity
 6. The current **Ogre::Entity** corresponding
