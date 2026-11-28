# SRML Game Tools 0.1

Android toolkit for Slime Rancher Mobile.

## Features

- Browse existing game worlds through Shizuku.
- Read and edit supported save data.
- Edit the currently supported Newbucks and inventory records.
- Create optional backups before editing.
- Browse, restore, and clear backup files.
- English and Russian interface.
- Dark interface theme.

## Compatibility

- Android 7.0 (API 24) or newer.
- Save format tested against Slime Rancher Mobile 1.1.1103.
- Shizuku service and permission are required to access the game's save directory.

This is an early, version-specific release. Only verified save fields and inventory record types are editable. Unknown save data is preserved; unsupported game versions or unrecognized structures may not be editable.

## Build

The GitHub Actions workflow **Build SRML Game Tools 0.1** builds a debug APK on pushes to `main` or by manual dispatch.

## Scope of this release

SRML Game Tools 0.1 contains the Save Editor and backup tools. APK modification and SRML Mod Menu prototypes are not included.
