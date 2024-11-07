# Operators
## Export All
This exports terrain, objects, heightmap, splatmap and density. If any are missing, it just skips them.
Terrain collection, Object collection and Density collection must be selected.
## Terrain
This exports all geometry in the selected Terrain collection. Materials are generated automatically and textures are converted to DDS format if they are not already.
The Blender project must be saved first, and the Terrain collection selected.\
![](https://raw.githubusercontent.com/wiki/CleverChaoFrontiers/Frontiers-Level-Creator-Blender-Addon/Images/wiki-docs/quick-export/terrain-collection-0.png)
### Collection management
Any sub-collections within the Terrain collection are exported as seperate terrain-models and btmeshes. This can be useful when your terrain-model reaches 100MB in size, which can cause freezing and other issues. Splitting up the terrain can solve this issue. Use of collections is also recommended for organisation purposes.

Adding the suffixes "_NoVis" or "_NoCol" onto the start of the name of a sub-collection ignores visual terrain or collision respectively for that collection. These suffixes are removed from the exported terrain-model and btmesh names.\
![](https://raw.githubusercontent.com/wiki/CleverChaoFrontiers/Frontiers-Level-Creator-Blender-Addon/Images/wiki-docs/quick-export/terrain-collection-1.png)
### Model instances
Instances for models can be made, which is useful for many reasons such as performance and storage usage, it creates a copy of an existing mesh and places it in another location.\
To do this, create any type of object (regular mesh object is the best option), and name it with the following format:\
INST("name-of-mesh", < Optional: visual/collision >)\
The first argument is the name of the collection you want to duplicate. The second argument is optional, and lets you choose whether to copy only the visual terrain or only the collision of the terrain. E.g. INST("BackgroundTree", visual)
Adding "InstOnly_" to the start of a collection name to make in instance-only - so the mesh won't appear at its original position but it will appear at the locations where it's instanced.\
![](https://raw.githubusercontent.com/wiki/CleverChaoFrontiers/Frontiers-Level-Creator-Blender-Addon/Images/wiki-docs/quick-export/terrain-collection-2.png)

## Objects
This exports all the Frontiers Objects in the selected Objects collection. The object exported is based on the name of the object, so renaming an object may cause it to not be recognised. Paths, PointLights and SpotLights are also exported regardless of name.
The Blender project must be saved first, and the Object collection selected.\
![](https://raw.githubusercontent.com/wiki/CleverChaoFrontiers/Frontiers-Level-Creator-Blender-Addon/Images/wiki-docs/quick-export/object-collection-0.png)
### Collection management
Any objects in sub-collections within the Object collection will export as seperate gedit files, which can be used in conjunction with the unused LayerVolume object to toggle gedit layers. It is also recommended for organisation purposes.\
![](https://raw.githubusercontent.com/wiki/CleverChaoFrontiers/Frontiers-Level-Creator-Blender-Addon/Images/wiki-docs/quick-export/objects-collection-1.png)
### Objects
Object can use either Simple parameters or Advanced parameters.
### Paths
Paths have numerous options:\
* Paths named ObjPath will export as a path that may be used by objects such as AutorunTrigger or Pulley for various purposes.\
* Paths named SVPath will export as a SideView path that may be used to create a track for a 2D section.\
* Paths named anything else will export as a grind rail.\
* Paths with the suffix "_Str" at the end will export the rail with no smoothing, however this is less useful than setting the handle type to "VECTOR" on individual nodes or multiple to straighten them.
* Paths with the suffix "_NoRot" will export the rail with no tilting, so it will always be upright.\
![](https://raw.githubusercontent.com/wiki/CleverChaoFrontiers/Frontiers-Level-Creator-Blender-Addon/Images/wiki-docs/quick-export/objects-collection-2.png)
### Lights
Lights use can use light properties for parameters instead of Simple parameters or Manual parameters.
## Heightmap
This exports a heightmap if one is present, if none is present then it clears the existing heightmap.
## Splatmap
This exports the splatmap, scale map and area map if they are attached to the heightmap
## Density
This exports density objects. The Density collection must be selected.\
![](https://raw.githubusercontent.com/wiki/CleverChaoFrontiers/Frontiers-Level-Creator-Blender-Addon/Images/wiki-docs/quick-export/density-collection-0.png)
# Advanced
### Don't Repack
This option prevents Quick Export from automatically repacking all of the PAC archives that have been edited.
### Writing Settings
These options allow you to set how file formats are handled when exporting.\
![](https://raw.githubusercontent.com/wiki/CleverChaoFrontiers/Frontiers-Level-Creator-Blender-Addon/Images/wiki-docs/quick-export/advanced-0.png)\
Permissions:
* Clear: Completely erases all files of this type before exporting
* Overwrite: Doesn't erase files of this type, but if an existing file is exported again, it is overwritten. Exported files that don't already exist are also still exported.
* Keep: Don't export files of this type at all, don't erase them, don't edit them

File types:
* Terrain [.terrain-model]
* Collison [.btmesh]
* Objects [.gedit]
* Density [.densitypointcloud]
* Heightmap [.dds Heightmap Tiles]
* Splatmap [.dds splatmap]
* Other Maps [.dds scale, area]
* Materials [.material]
* Textures [.dds]
* UV-anim [.uv-anim]
* pcmodel [.pcmodel]
* pccol [.pccol]
* Other [.pt-anim, .path, .pxd, .pcrt, .light, .model, .fxcol, .vat]