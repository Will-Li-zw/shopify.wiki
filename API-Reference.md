Welcome to the Shopify wiki!
This is the summary of the RESTful services integration tests using HTTP requests.
## Test Cases for Inventory
|   Title | Create an inventory |
| :-------: | :-------------: |
| PATH | /inventory |
| Method | POST |
| URL example |localhost:8081/inventory?name=apple1&desc=sweet&stock=100 |
| Success Response |{ "inventoryId": 1, "inventoryName": "apple1","desc": "sweet", "stock": 100 }|
| Description | Create an inventory with its name, description and stock number.|

|   Title | Update an inventory |
| :-------: | :-------------: |
| PATH | /updateInventory |
| Method | PUT |
| URL example |localhost:8081/updateInventory?id=1&name=ff |
| Success Response |{ "inventoryId": 1, "inventoryName": "ff","desc": "sweet", "stock": 100 }|
| Description | Update an inventory with its name, description, or stock number.|

|   Title | Delete an inventory |
| :-------: | :-------------: |
| PATH | /updateInventory |
| Method | DELETE |
| URL example |localhost:8081/deleteInventoryByName?name=ff|
| Success Response |delete succeed|
| Description | Delete an inventory with its name.|


|   Title | Get an inventory |
| :-------: | :-------------: |
| PATH | /getInventoryByName|
| Method | GET |
| URL example |localhost:8081/getInventoryByName?name=apple2|
| Success Response| {"inventoryId": 1, "inventoryName": "apple2","desc": "sweet", "stock": 100 }|
| Description | Get an inventory with its name.|

|   Title | Get all inventories |
| :-------: | :-------------: |
| PATH | /getAllInventory|
| Method | GET |
| URL example |localhost:8081/getAllInventory|
| Success Response |[{"inventoryId": 1, "inventoryName": "apple2","desc": "sweet", "stock": 100 }]|
| Description | Get all inventories.|

## Test Cases for Inventory Group
|   Title | Create a group |
| :-------: | :-------------: |
| PATH | /api/inventory_group |
| Method | POST |
| URL example |localhost:8081/api/inventory_group|
| Body | {"name" : "Group1"} |
| Success Response |{ "groupId": 1, "name": "Group 1","groupItems": [] }|
| Description | Create an inventory group with its name|

|   Title | Add an inventory to group |
| :-------: | :-------------: |
| PATH | /api/inventory_group/addItem/{groupId}/to/{itemId}|
| Method | PUT |
| URL example |localhost:8081/api/inventory_group/addItem/1/to/1|
| Success Response |{ "groupId": 1, "name": "Group 1","groupItems": [{ "inventoryId": 1, "inventoryName": "apple1","desc": "sweet", "stock": 100 }] }|
| Description | Create an inventory with its name, description and stock number.|

|   Title | Remove an inventory from group |
| :-------: | :-------------: |
| PATH | /api/inventory_group/deleItem/{groupId}/from/{itemId}|
| Method | DELETE |
| URL example |localhost:8081/api/inventory_group/deleteItem/1/from/1|
| Success Response |{ "groupId": 1, "name": "Group 1","groupItems": [] }|
| Description | Remove an inventory with its id from a group.|
