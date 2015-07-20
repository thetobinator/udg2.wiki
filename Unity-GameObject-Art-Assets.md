Some art assets are being made by using Unity's built in GameObject primitives.
I did this to avoid having to track too many model files, but Unity makes new files for these objects anyway.
The other reason is so that objects can break.

The suffix _uo on prefabs stands for Unity Object.

In iGame3D we fed some kind of data into the particle emitters. Bones? Then the particle emitter spit out geometry connected to bones to produce object destruction. Great stuff. We could maybe do that again but I want to avoid any other 3D packages for as long as it takes.

[Mesh Maker](https://www.assetstore.unity3d.com/en/#!/content/11625) looks promising.

At the  beginning I named the parts of the prefab objects after bones, I was going to try animation on them, but ended up scripting Rigidbody action to make them break. Later objects got more complicated and I did a lot of duplicating parts without renaming them.

Currently the BreakableBarricades.cs script takes a public hitpoint value and reduces it if there is a trigger event with a object tagged as a Zombie, when hit points reach zero the main object loses its rigidbody while all it's child objects get rigidbodies and fall apart.

The walktoclick.cs script currently will stop a tagged Zombie at an object tagged as  Barricade until the barricade hitpoints are reduced to zero, although the stopping at the barricade part is  buggy.


July 17 2015

## Prefabs

**Doors**
* door_wood_uo

**Fences**
* fence_wood1_uo
* fence_wood1_uo

**Barricades**
* Barricade_wood_uo

**Furniture**
* Chair_wood_uo