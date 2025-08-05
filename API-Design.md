## Endpoints

1- POST/create_configs
**Input:**</br>
+obj_path: String
+mtl_path: String
+config_path: String
**Output:**
response: Status Code
side effect: Writes map configs to configs folder

2- POST/create_maps
**Input:**
Output:
response: Status Code
side effect: Writes map files to the maps folder

3- GET/get_config_path
**Input:**
Output:
response: Path of the configs folder

4- GET/get_map_path
**Input:**
Output: Path of the maps folder