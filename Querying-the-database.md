## Introduction

`huntsman-drp` uses a `mongoDB` database to store metadata. `mongoDB` databases can store nested items which are similar to python dictionaries. It is recommended to familiarise yourself with the basics `mongoDB` before proceeding.

The relevant `mongoDB` terminology is as follows:

- Document: A single item in the database. This is in some sense equivalent to a "row" in a standard database table, but can be a nested object.

- Collection: A collection is similar to a table in a standard database, but contains a set of documents. Documents in a collection do not have to share the same data structure.

# Collections

In `huntsman-drp`, there are several collections:

- `RawExposureCollection`: This is used to store metadata for all raw exposures. Each document pertains to a single exposure.

- `MasterCalibCollection`: This stores metadata for archived master calibs. Each document pertains to a master calib.

