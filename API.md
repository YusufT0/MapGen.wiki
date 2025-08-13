# API Endpoints

This section outlines the available API endpoints provided by the backend service.

## POST /create_configs

**Description:**  
Creates configuration files using the provided `.obj`, `.mtl`, and `config.yaml` file paths. The resulting configs are saved in the `configs` directory.

**Input:**
- obj_path: string
- mtl_path: string
- config_path: string

**Output:**
- response: HTTP status code

**Side Effect:**
- Writes map configuration files to the `configs` directory.

## POST /create_maps

**Description:**  
Generates map files based on the existing configuration files.

**Input:**
- base_map: string 

**Output:**
- response: HTTP status code

**Side Effect:**
- Writes map files to the `maps` directory.

## GET /get_config_path

**Description:**  
Returns the absolute path to the `configs` directory.

**Input:**
- (None)

**Output:**
- response: string (path to the configs directory)

## GET /get_map_path

**Description:**  
Returns the absolute path to the `maps` directory.

**Input:**
- (None)

**Output:**
- response: string (path to the maps directory)