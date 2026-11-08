# Getting started

Download the release of your system from
[the releases](https://github.com/sebosp/swarmy/releases/latest); the app updates itself. The
details are in [Installation](https://github.com/sebosp/swarmy/blob/main/docs/Installation.md).

1. **Config**: the replays directory, the Map Caches Path (where the maps are downloaded from
   Blizzard's depot, once per map), the duplicate replays folder and the new replays watcher.
   The theme and the accessibility options are below them.

   ![Config](https://raw.githubusercontent.com/sebosp/swarmy/main/docs/screenshots/config.png)

2. **Scan** counts the replays and shows the snapshot. Find duplicates moves the replays with the
   same contents to the duplicates folder, nothing is deleted.

   ![Scan](https://raw.githubusercontent.com/sebosp/swarmy/main/docs/screenshots/scan.png)

3. **Optimize** reads the replays into the snapshot: Arrow files per day in `ipcs` of the replays
   directory. Only the new replays are read when it runs again; Rebuild from scratch reads them
   all.

   ![Optimize](https://raw.githubusercontent.com/sebosp/swarmy/main/docs/screenshots/optimize.png)

4. With the watcher on, a banner tells when there are new replays to add.

   ![New replays](https://raw.githubusercontent.com/sebosp/swarmy/main/docs/screenshots/new_replays_banner.png)

The app can also use the snapshot of another computer: Config, Remote Backend, the address of a
`swarmy --serve` and its key. See [[Browser version]].
