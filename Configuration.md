# An overview of configuration settings.

## Physical Materials
**DefaultPhysicalMaterial** : FName  
The fallback material tag to be used when the physical material cannot be determined from a hit result.  
Though stored as an FName, this really points to a gameplay tag.

**SurfaceTypes** : FTBPhysicalSurfaceMappings  
Contains the mappings between material names and surface types.

**MaterialPropertiesTable** : TSoftObjectPtr\<UDataTable\>  
Data table containing various materials and their properties.  
This is used as a fallback when a material cannot be determined from the built-in table.  
If bOverridePhysMats is set to true, then this table will be used as the primary means of material lookup. (This is slower)

**bOverridePhysMats** : bool  
Whether or not to use the MaterialPropertiesTable as the primary source for material information.

## Ballistics

### Advanced