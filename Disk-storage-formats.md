## Background
From release 0.6.0, a new way of backward compatibility for storage formats will be rolled out. This feature is a part of our commitment to the reliability of Skytable as upgrading to a newer version shouldn't mean loss of data. This wiki article lists the names of in-memory storage formats that also correspond to the disk storage formats that have been or will be used. You will find this helpful when migrating to newer storage formats.

## Formats

| Storage(table) format |  Versions  | Notes |
|----------------|------------|-------|
|Litestore|0.3.0|Simple serialization/deserialization, expensive copies, hard concurrency|
|Fastcopy|0.3.1-0.5.2|Unzipped ser/de, fast copies, hard concurrency|
|Sparrowlock|~0.6.0|Rapid ser/de, fast copies, easy concurrency|

## Upgrades

This is all that would need to be done to upgrade datasets from the 0.6 release:
```sh
skyd upgrade -f <format>
```
So, for a user upgrading from 0.5.2 to 0.6.0, they'll need to run:
```sh
skyd upgrade -f fastcopy # or `skyd upgrade --from fastcopy`
```
before starting the database server.
