# Changelog

## [2.1.0] - 2026-12-17
### Important
- This package adds migration file (migration.json) for automatic migration. At the time of writing, this Frends feature is not available and will be added in a future Frends release.

## [2.0.0] - 2026-10-23 UNLISTED, use 2.1.0)

> This version has been unlisted from the official NuGet feed and is no longer available for new installations or upgrades.
> Please use 2.1.0 instead. Existing 2.0.0 installations can remain as they are.

### Changed
- Upgraded the Task to target .NET 8.
- **[Breaking Change]** The `Source`, `Destination` and `Info` parameters are now grouped under a single `Input` tab.
- **[Breaking Change]** Renamed the `ThrowErrorOnFail` option to `ThrowErrorOnFailure`.
- When `ThrowErrorOnFailure` is disabled, any error is now returned in the new `Error` property of the result instead of being thrown.

### Added
- Added the `ErrorMessageOnFailure` option for defining a custom error message.
- Added the `Error` property to the result.

## [1.3.0] - 2024-12-11
### Fixed
- Fixed issue with Task not throwing even when retry failed.

## [1.2.0]
### Added
- Added check for file checksum and size.
- Added retry attempts parameter to retry the transfer if checksum or file size differs.

## [1.1.1] - 2024-01-18
### Added
- Added setup for FtpClient.ReadTimeout, FtpClient.DataConnectionConnectTimeout and FtpClient.DataConnectionReadTimeout which were all defaulting to 15 seconds.

## [1.1.0] - 2023-09-12
### Added
- Added search for local certificates from machine certification store.
- [Breaking] Added parameters ClientCertificationName and ClientCertificationThumbprint for exclusive search of client certification.

## [1.0.2] - 2023-08-03
### Added
- Operations log improvements.

## [1.0.1] - 2022-11-25
### Changed
- Connection.BufferSize documentation update. Value is set as bytes instead of KBs.
- Removed Connection.ClientCertificatePath's default value.
- Updated Task's return fields documentation.

## [1.0.0] - 2022-05-29
### Changed
- Initial implementation
