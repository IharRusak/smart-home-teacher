# Changelog

## 1.2.5

### Fixed
- Store learned entity aliases in Home Assistant's Entity Registry using its aliases set.
- Keep a learned alias only when Home Assistant's follow-up probe resolves the request to the selected entity. Grammar matches with no resolved target are rolled back.

### Improved
- Clarify the separation between entity aliases and fixed-target custom Assist phrases.

### Safety
- Alias verification uses Home Assistant's non-executing intent probe and never runs a device or script service.

## 1.2.1

Repository extracted from the supplied Smart Home Teacher installer, preserving its embedded Home Assistant integration files and runtime behavior.

Packaging changes in this repository:
- Split the integration into standard `custom_components/smart_home_teacher` files.
- Added HACS repository metadata and GitHub static validation.
- Added installation, architecture, development and safety documentation.
- Did not include the original host-level installer because it removes prior project files, edits HA storage/configuration and restarts containers.
