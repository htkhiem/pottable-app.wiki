## Database name
pottable_def.db
Located in res/raw
## Helper class
DatabaseHelper in java/tpp.pottable
### Public methods:
* public DatabaseHelper(Context context) : init the thing
* public void updateDataBase() throws IOException : updates it when user add a new plant (not now)
* public boolean openDataBase() throws SQLException : reports success or failure
* public synchronized void close() : overrides close method of superclass cause I like this name
