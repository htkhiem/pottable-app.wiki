# Database name and helper class
pottable_def.db in **res/raw**.\
Helper class is DatabaseHelper (package name: tpp.pottable.sqlite.DatabaseHelper)\
# How our database works
The database currently has 1 table only (named **Finalised_List**), which consists of 11 columns:
* **id:** Each plant has a simple integer ID for easy querying.
* **NAME:**
* **NAME_SCI:**
* **CATEGORY:**
* **LIFESPAN:**
* **SUN:**
* **WATER:** 
* **SOIL:** 
* **FERT_FREQ:**
* **FERT:**
* **SPACE:**
* **PROBS:**         


## Helper class details
Currently it can query a specific plant's information given its ID or list out all plants in a category. As for listing, a List of PlantInfo objects are created. These objects contains just enough information for the plants list (i.e. water, soil quality,... for the icons, name for display and id for calling on touch).
### Public methods


