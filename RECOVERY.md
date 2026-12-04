# Tonalden · Backup and recovery

Your **Data** folder contains the catalog, playlists, artwork, preferences,
history and recovery information. Your original music files remain separate.
Preserve both when planning backups.

## Back up

Use Library Care → Backups to create a consistent catalog/artwork/recovery backup.
For a complete manual portable transfer, fully close Tonalden, then copy or ZIP
the **entire Data folder**, including all subfolders and supporting files.
Do not copy only library.sqlite. Retain Backups, Restored, OperationBackups and
restore markers when present. Store another copy away from the working computer.

## Restore or update

1. Fully close the app. Preserve the current app, complete Data and backup.
2. Restore into a separate app folder or use the app's backup/restore workflow.
   An in-app restore prepares a verified separate Data tree for an explicit restart
   and retains current data. Do not mix files from different catalog copies.
3. Open that copy and verify expected tracks, playlists, ratings, artwork and
   history before relying on it. Music must still be available at its selected
   path. Use Library Care → Missing files to review relinking if paths changed.
4. If paths or recovery files are missing, preserve the available material and
   investigate before applying further file changes. Do not delete database
   companion files or recovery markers to force a successful open.

Catalog/artwork undo and physical file changes have separate histories. Restoring
an older database cannot recreate permanently lost music or automatically reverse
operations performed on real files. Keep the corresponding music backup and
operation history. Relinking without a recorded content hash requires an explicit
unverified confirmation in the app.
