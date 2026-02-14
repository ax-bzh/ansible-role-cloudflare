# Changelog

All notable changes to this role will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2024-01-15

### Added
- Initial release of Cloudflare DNS management role
- DNS A record creation, update, and deletion
- Input validation with regex patterns for all parameters
- Cloudflare proxy (orange cloud) support
- TTL configuration support
- Solo record mode (remove duplicates)
- Comment support for records
- Complete role documentation (README.md)
- Ansible Galaxy metadata (meta/main.yml)
- Lint configuration files (.yamllint, .ansible-lint)

---

## Change Types

- `Added` for new features
- `Changed` for changes in existing functionality
- `Deprecated` for soon-to-be removed features
- `Removed` for now removed features
- `Fixed` for any bug fixes
- `Security` for vulnerability fixes
