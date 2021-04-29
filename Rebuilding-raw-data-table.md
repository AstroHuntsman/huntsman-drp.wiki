Sometimes it is necessary to rebuild the data archive (i.e. remove all documents from the raw exposure table) e.g. after a major update. If you are sure you want to do this, do the following:

```
from huntsman.drp.collection import RawExposureCollection

col = RawExposureCollection()
documents = col.find()
col.delete_many(documents)

assert not table.find()
``` 

This will not affect the raw FITS images.