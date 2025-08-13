## 1. Programming Language & Core Framework
- **Python 3.8+** 
- **Unity (C#) 6.1**

## 2. Core Libraries

### File I/O & Configuration Management
- **PyYAML** - YAML configuration file parsing and validation
- **FastAPI** - API Library
- **json** - JSON file handling 
- **os** - File system operations and path management
- **pathlib** - Modern path handling
- **glob** - File pattern matching for config discovery

### 3D Geometry & Mesh Processing
- **trimesh** - Primary 3D mesh processing library
  - Mesh loading (.obj, .stl, .dae, .glb)
  - Mesh manipulation and transformations
  - Mesh export in multiple formats
- **numpy** - Numerical operations for 3D transformations
- **scipy** - Advanced mathematical operations for geometry

### Data Processing & Validation
- **jsonschema** - YAML/JSON configuration validation
- **pydantic** - Data validation library

## 3. Augmentation & Environment Manipulation

### Mathematical Operations
- **numpy** - Matrix operations, rotations, translations
- **scipy.spatial** - Spatial transformations and geometric calculations
- **math** - Basic mathematical functions

### Potential 3D Libraries
- **Open3D** - Advanced 3D data processing 
- **PyMeshLab** - Mesh processing algorithms
- **matplotlib** - 3D visualization for debugging/preview

## 4. Utility Libraries

### Logging & Error Handling
- **logging** - System logging and debugging
- **traceback** - Enhanced error reporting
- **warnings** - Warning management

### Performance & Optimization
- **tqdm** - Progress bars for long operations

## 5. File Format Support

### Input Formats
- **.yaml** - Configuration files
- **.fbx** - Unity model files

### Output Formats
- **.obj** - Wavefront OBJ
- **.stl** - STL meshes
- **.glb** - Binary glTF

## 6. Testing Strategy and Frameworks

### Python Backend Testing - pytest
- Cover API endpoints, configuration file validation, 3D mesh processing functions, and other critical logic.

### Static Code Analysis - pylint (Python)
- Integrated into the CI/CD pipeline, ensuring consistent code standards before merging changes.

### Unity C# Testing - Unity Test Framework (UTF)
- Unity-related code, including scene management, model importing and UI functionality.
- The NUnit framework is used to write structured unit and integration tests for C# in Edit and Play Mode.