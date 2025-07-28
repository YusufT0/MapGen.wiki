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

Users can export the final augmented map as modified .dae or .obj mesh.


## Non-Functional Requirements

### Usability

Users can add or modify meshes using UI tools like buttons, lists etc.

### Cross-Platform Support

The tool should run on Windows, macOS, and Linux.

### Performance

Real-time preview should stay responsive during object manipulation.

### Modularity

The system must separate UI logic and processing logic for easy future upgrades or feature additions.

### Offline Functionality

The application should work entirely offline after installation—no internet connection required for any feature.

### Security

The tool must not execute or access arbitrary scripts in imported files.

File system access should be limited to user actions like importing/exporting only.

### Error Handling

Must provide feedback on issues like invalid file formats or geometry problems.

App should recover from backend crashes or corrupted input.

### Extensibility

Designed in a way that new features can be added by users.

