# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- API endpoint for sending single letters without a shipment.
- Admin page for viewing api letters and deactivating api users.
- Added get_pdf param to get_letter api endpoint to allow not downloading letter files.

### Changed

- Added created_by and post_type to letters db table to support single letters.
- Made shipment_id nullable in letters db table.
- Api users can not be deleted if any letters are attached to them.
- Added indexes to the letters, nemsms messages and registration tasks db tables.
- Updated the README: Gotenberg, NemSMS, the missing OIDC variables, the certificate path and the cleanup cron job.
- Added a link to the user documentation in the README.
- Removed the unused `qdrantnet` network and `./ui` mount from `docker-compose.server.yml`

### Fixed

- Render docx templates in a Jinja sandbox, so that a template cannot run code.
- Escape merge values, so that values with `&` or `<` show correctly in letters.

## [0.4.0]

### Changed

- Bumped required Python version to 3.14.
- Upgraded all dependencies to their latest versions.

## [0.3.1]

### Fixed

- Fixed null-pointer error in js script when fetching attached files.

## [0.3.0]

### Added

- Option to add attached files to Digital Shipments.
- API endpoint to get attached files from a shipment.

### Changed

- Updated nginx configuration.
- Made Memo Label optional for Fjernpost.
- Made shipment order of letters stable to ensure proper caching.

## [0.2.0]

### Added

- Shipments can now be sent as physical mail (Fysisk Post) or as Digital Post with physical fallback.

### Fixed

- Added error handling on syntax errors in templates.
- Bumped nginx max file size to 10mb.

## [0.1.0]

### Added

- Changelog!
- PR workflows.
- Version number in UI.
- Letters can now be sent to CVR-numbers.

### Fixed

- Refactored send_post.py and fixed minor issues.

### Changed

- Changed API auth flow to JWT based auth.
- Updated docker file to use uv.lock.
- Bumped dependencies.

## [0.0.1]

- Initial release

[Unreleased]: https://github.com/itk-dev-rpa/OpenPostbud/compare/0.4.0...HEAD
[0.4.0]: https://github.com/itk-dev-rpa/OpenPostbud/releases/tag/0.4.0
[0.3.1]: https://github.com/itk-dev-rpa/OpenPostbud/releases/tag/0.3.1
[0.3.0]: https://github.com/itk-dev-rpa/OpenPostbud/releases/tag/0.3.0
[0.2.0]: https://github.com/itk-dev-rpa/OpenPostbud/releases/tag/0.2.0
[0.1.0]: https://github.com/itk-dev-rpa/OpenPostbud/releases/tag/0.1.0
[0.0.1]: https://github.com/itk-dev-rpa/OpenPostbud/releases/tag/0.0.1
