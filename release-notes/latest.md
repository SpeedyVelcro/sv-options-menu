### Features
- `OptionAccessor` now has the method `has_started()`, which passes
  on the value of `OptionsLifecycle.has_started()`.
- Added `has_option` and `has_option_by_keys` methods to `GameOptions`
  for checking if an option exists without throwing an error.
- Added `option_exists` method to `OptionAccessor`, which passes on
  the value of `OptionAccessor.has_option()`.

### Fixes
- Fixed projects using SV Options Menu showing unsaved changes when
  opened, even though nothing was changed.

