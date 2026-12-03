# Changelog

## [2.1.1](https://github.com/Mifiel/ruby-api-client/compare/v2.1.0...v2.1.1) (2026-12-03)


### Bug Fixes

* PATCH document and template updates ([#24](https://github.com/Mifiel/ruby-api-client/issues/24)) ([94a81f8](https://github.com/Mifiel/ruby-api-client/commit/94a81f8a979671e504ef02ebb308f1f95d411d66))

## v2.1.0 - 2026-10-11

- Add account-level webhook subscriptions and queued or instant triggering.
- Slim the README to installation and client setup. The API reference stays at docs.mifiel.com.

## v2.0.0 - 2026-08-25

### Breaking changes

- Require Ruby >= 3.2. Ruby 2.6 through 3.1 are no longer supported.
- Require `api-auth` ~> 2.0. Request signatures use a SHA1 digest.

### Changed

- Run continuous integration on GitHub Actions for Ruby 3.3, 3.4, and 4.0 against Rails 7 and 8.
- Remove Travis CI and the Rails 6 appraisal.
