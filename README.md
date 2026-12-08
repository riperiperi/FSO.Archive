# FSO.Archive

![Sunrise Crater](./preview.png)

This repository is used to track versions of the Sunrise Crater Archive data, usable with [FreeSO.](https://github.com/riperiperi/FreeSO)

The Sunrise Crater Archive contains the data from the Official FreeSO Server as of "The Save Date" (December 6th 2024), with a few notable changes:

- The database has been converted from MySQL into SQLite, to be compatible with the Archive Client.
  - Notably, object inventory save states have moved into the database, rather than loose files in the Objects folder.
  - This makes it much easier for users to host Archive servers themselves, as they don't need to set up a separate database.
- Event lots have been restored to relatively playable states, and all have "behind the scenes" signs written by myself.
- The Final Town Hall has been updated with lot links to events, player's choice and M.O.M.I's choice.
- Identifying information, such as the entire user/authentication tables, ingame mail, certain private signs and similar things have been removed or blanked out.
- Some offensive content has been removed.
  - I only removed cases that were extreme, and obviously only what I could find. The threshold for removal was quite high, so don't worry about any crass property or sim names - they're all there.
- Properties that lost a lot of objects due to roomies moving out were reverted to an older backup, where available.
- Lot thumbnails, 3D facades and hollow saves (surrounding lots) have been updated.
- The gizmo filters now point to properties that won the Annual FreeSO Awards, at least the properties that are still around.
- Lot and avatar activity from March 2020 to December 2024 have been restored, and are used to populate the top 100 and neighborhood dialogs.
- A bunch more minor changes.

This data won't change from now on a larger scale, but if people find something has been lost/damaged (or I find a way to make the events more playable that can't be done with the client/objects alone) I might release an updated version.