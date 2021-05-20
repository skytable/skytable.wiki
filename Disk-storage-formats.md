## Background
From release 0.6.0, a new way of backward compatibility for storage formats will be rolled out. This feature is a part of our commitment to the reliability of Skytable as upgrading to a newer version shouldn't mean loss of data. This wiki article lists the names of in-memory storage structures (and strategies) that also correspond to the disk storage formats that have been or will be used. You will find this helpful when migrating to newer storage formats.

## Formats

| Storage format (strategy) |  Versions  | Notes |
|----------------|------------|-------|
|Elstore|0.3.0|Simple ser/de, expensive copies, hard concurrency|
|Neocopy|0.3.1-0.5.2|Unzipped ser/de, fast copies, hard concurrency|
|Sparrowlock|~0.6.0|Fast ser/de, fast copies, easy concurrency|

## Upgrades

This is all that would need to be done to upgrade datasets from the 0.6 release:
```sh
skyd upgrade -f <format>
```
So, for a user upgrading from 0.5.2 to 0.6.0, they'll need to run:
```sh
skyd upgrade -f neocopy # or `skyd upgrade --from neocopy`
```
before starting the database server.
