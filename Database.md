# Database name and helper class
pottable_def.db in **res/raw**.\
Helper class is DatabaseHelper (package name: tpp.pottable.sqlite.DatabaseHelper)\
# How our database works
## The database table
The database currently has 1 table only (named **Finalised_List**), which consists of 11 columns:
* **id:** Each plant has a simple integer ID for easy querying.
* **NAME:** Vietnamese name.
* **NAME_SCI:** Scientific name.
* **CATEGORY:** Category which the plant belongs to.
* **LIFESPAN:** How long does one usually live?
* **SUN:** Integer, represents sunlight requirements.
* **WATER:** Integer, represents watering requirements.
* **SOIL:** Integer, represents soil requirements.
* **FERT_FREQ:** Integer, represents how often the pot needs to be fertilised.
* **FERT:** Integer, represents preferred fertiliser type.
* **SPACE:** Integer, represents space requirements.
* **PROBS:** Text field describing potential problems that might crop up with this plant species.        
## Database object
Each "data slot" (plant) in the database can be constructed into an object. For displaying plant information (no planted date, no upcoming care actions,...) we use class PlantInfo.\
This class is in package tpp.pottable.sqlite.model.PlantInfo.
Each contains data from several (or each of) the columns listed above.\
For example, in order to display detailed information about a plant when clicked upon in the Database tab, a "complete" PlantInfo object should be created, which will query all information about that plant.\
 However, if created by getCatPlantInfo(category), for example when listing out all plants in a category to show as cards in the GUI, a List (array) of "partial" PlantInfo object querying only id, NAME, SUN, SOIL, WATER, SPACE will be created. This is because listing out all the plants might get resource-intensive on older phones and we will not display all the info right away anyway (only the four round icons, name and picture).\
As it currently stands, the database has no ability to contain or query images, so let's just use a single placeholder one for all queried plants in the listview.
## PlantInfo details:
Each PlantInfo object has these getter functions (for extracting info it):
* getID
* getCategory
* getName
* getNameSci
* getLifespan
* getSun
* getWater
* getFertFreq
* getFert
* getSoil
* getSpace
* getProbs

Calling a getter will return the corresponding info. For example:\
`int starfruit_id = starfruitInfo.getPlantID();` 
will write the id of star fruit in the database (in this case, the star fruit's PlantInfo is the object starfruitInfo, queried from the database by getPlantInfo() (described below) beforehand) into the integer variable "starfruit_id".\

As for setters, simply replace "set" with "get" and provide the corresponding information to be put in that slot. For example:\
`
int newID=10;
starfruitInfo.setID(newID);
`
will set star fruit's ID to 10.


## Helper class details
Currently it can query a specific plant's information given its ID or list out all plants in a category. These two functions are:
### getPlantInfo(long id)
By giving it the id of the plant you need info about (for example, to draw a card in the list), it will construct a "complete" PlantInfo object whose info can then be accessed using the corresponding getters. [stub, TBD] For example:\
`
PlantInfo starfruitInfo = DatabaseHelper.getPlantInfo(3);
`
This will create a new StarfruitInfo object which contains all info about star fruit (id 3 for example) queried from the database. Note that since getPlantInfo(x) is defined inside DatabaseHelper, it's a member function (you must call it using the dot operator _DatabaseHelper._).
### getCatPlantInfo(String category)
By giving it a category name (for when the user clicks on a category and all plants in that category appears), this function will return a List of "partial" PlantInfo objects (details above). For example:\
`
List<PlantInfo> ListCommon = getCatPlantInfo("Common");
`
will create a List that contains all PlantInfo objects that are in the "Common" category. Note again that these PlantInfo objects will be "partial", not "complete" to save memory.\

[subject to change cause my codebase is so shitty it might break if you gaze at it]
