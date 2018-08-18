Start the mongo client. 

```
mongo
```

Then switch to the correct db

```
use DriveFS
```

then drop the tables

```
db.GDriveData.drop();
db.settings.drop();
```