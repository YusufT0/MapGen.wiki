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

## POST /upload_model_config

**Description:**  
Uploads a base model file (.obj + .mtl) and a single config file (.yaml) to the uploads directory.

**Input:**
- obj_path: string
- mtl_path: string
- config_path: string

**Output:**
- response: HTTP status code

**Side Effect:**
- Writes config file and base map files to the `uploads` directory.

## POST /create_maps

**Description:**  
Generates map files based on the existing configuration files.

**Input:**
- base_map: string 

**Output:**
- response: HTTP status code

**Side Effect:**
- Writes map files to the `maps` directory.


## GET /start_progress/{task_id}

**Description:**  
Starts progress tracking. The process is monitored via WebSocket. Called before map generation.

**Input:**
- task_id: string — Unique task identifier

**Output:**
- response: JSON message confirming that progress tracking has started

**Side Effect:**
- Starts an internal async task that progress values (0.0 to 1.0)

## DELETE /clear_configs

**Description:**  
Deletes all files in the configs directory except for info.txt.

**Input:**
- (None)

**Output:**
- response: JSON status message

**Side Effect:**
- Clears all config files in the configs folder except info.txt

## DELETE /clear_maps

**Description:**  
Deletes all files in the maps directory except for info.txt.

**Input:**
- (None)

**Output:**
- response: JSON status message

**Side Effect:**
- Clears all map files in the maps folder except info.txt

## DELETE /clear_uploads

**Description:**  
Deletes all files in the uploads directory except for info.txt.

**Input:**
- (None)

**Output:**
- response: JSON status message

**Side Effect:**
- Clears all config file and map files in the uploads folder except info.txt
