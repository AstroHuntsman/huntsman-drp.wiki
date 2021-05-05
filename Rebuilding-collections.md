Sometimes it is necessary to rebuild the data archive (i.e. remove all documents from the raw exposure table) e.g. after a major update. If you are sure you want to do this, do the following:

```
from huntsman.drp.collection import RawExposureCollection

col = RawExposureCollection()
col.delete_all(documents, really=True)  # May take some time

assert not col.find()
``` 

This will not affect the raw FITS images.


It may also be necessary to remove metrics from the collection (e.g. to trigger them to be reprocessed). This can be done like this:
```
from huntsman.drp.collection import RawExposureCollection
col = RawExposureCollection()

for doc in col.find():
    with suppress(KeyError):
        del doc["metrics"]["calexp"]
        col.replace_one(doc, doc)
```