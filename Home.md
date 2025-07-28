# MapGen
MapGen is a desktop map augmentation tool that allows users to import, modify, and export 3D map files with custom objects and preferences.

## Functional Requirements
### Map Import

Users can import existing .dae or .obj mesh files, typically used as base map geometry. Tool is going to make augmentation on this imported file.

### Model Editing & Augmentation

Users can modify the imported mesh and augment it by:

* Editing the main geometry (e.g., raising/lowering ground or terrain parts)
* Adding primitive shapes (e.g., cubes, prisms)
* Inserting custom models
* Moving, rotating, and scaling objects
* Removing or editing existing mesh elements

This modifies can be made by hand or automatically based on user preferance.

### Custom Model Support

Users can import their own 3D models and place them on the base map as part of the augmentation.

### Real-Time Preview

A built-in 3D viewer displays both the original and augmented map in real time, allowing users to interactively inspect changes.

### Exporting Augmented Maps

Users can export the final augmented map as:

Modified .dae or .obj mesh
