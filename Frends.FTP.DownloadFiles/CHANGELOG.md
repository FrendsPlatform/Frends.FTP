# Changelog

## [2.4.0] - 2026-12-21
### Important
- This package adds migration file (migration.json) for automatic migration of parameters from the previous major version to 2.0.0. At the time of writing, this Frends feature is not available and will be added in a future Frends release.

## [2.3.0] - 2026-10-15
### Changed
- Improved internal code documentation.

## [2.2.0] - 2026-10-14
### Changed
- Updated documentation

## [2.1.0] - 2026-08-24
### Fixed
- Fixed XML documentation: corrected `<returns>` tag to match actual `Result` class properties, fixed incorrect parameter references in `<frendsdocs>` and improved `<param>` descriptions.

## [2.0.0] - 2026-07-30
### Changed
- **Breaking change**: The task method signature has been updated to consolidate the Source, Destination, and Info parameters into a single `Input` parameter tab. Existing flows using this task will need to be updated to use the new `Input` parameter structure.
- Upgraded target framework from net6.0/netstandard2.0/net471 to net8.0.
- Renamed `ThrowErrorOnFail` option to `ThrowErrorOnFailure` for consistency with Frends standards.
- Added `ErrorMessageOnFailure` option for a custom error message when the task fails.
- Added `Error` property to the task result, containing error details when the transfer fails and `ThrowErrorOnFailure` is disabled.
- Updated package metadata: added Company, Product, and updated PackageProjectUrl to https://frends.com/.

## [1.3.0] - 2026-04-02
### Fixed
- Fixed: Added missing changelog and restored redirection to source code.

## [1.2.0] - 2024-08-23
### Changed
- Updated the Newtonsoft.Json package to version 13.0.3.

## [1.1.3] - 2024-01-30
### Fixed
- Fixed bug when using wildcard filemask and no source files were found.

## [1.1.2] - 2024-01-16
### Improved
- Improved Operations log by adding more logging steps.

## [1.1.1] - 2024-01-04
### Added
- Added setup for FtpClient.ReadTimeout, FtpClient.DataConnectionConnectTimeout and FtpClient.DataConnectionReadTimeout which were all defaulting to 15 seconds.

## [1.1.0] - 2023-09-12
### Added
- Added search for local certificates from machine certification store.
- [Breaking] Added parameters ClientCertificationName and ClientCertificationThumbprint for exclusive search of client certification.

## [1.0.4] - 2023-08-08
### Changed
- Moved client.EncryptionMode setting to be done if UseFTPS is enabled.

## [1.0.3] - 2022-11-22
### Changed
- Connection.BufferSize documentation update. Value is set as bytes instead of KBs.
- Removed Connection.ClientCertificatePath's default value.

## [1.0.2] - 2022-08-25
### Fixed
- Fixed RestoreModified method to use the whole path of the destination file and not just the name.
- Fixed logging of successful transfer to use the name of the file and not reference of FileItem class.

## [1.0.1] - 2022-06-15
### Fixed
- Added DisplayFormat annotation to the Connection ClientCertificatePath input field.

## [1.0.0] - 2022-06-06
### Changed
- Initial implementation
