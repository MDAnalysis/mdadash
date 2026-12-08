# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!--
The rules for this file:
  * entries are sorted newest-first.
  * summarize sets of changes - don't reproduce every git log comment here.
  * don't ever delete anything.
  * keep the format consistent:
    * do not use tabs but use spaces for formatting
    * 79 char width
    * YYYY-MM-DD date format (following ISO 8601)
  * accompany each entry with github issue/PR number (Issue #xyz)
-->

## [Unreleased]

### Authors

<!-- GitHub usernames of contributors to this release -->

??/??/?? PardhavMaradani

### Added

<!-- New added features -->

### Fixed

<!-- Bug fixes -->

### Changed

<!-- Changes in existing functionality -->

- Updated Van Der Waals energy key changed in imdclient 0.3.0 (PR #123)

### Deprecated

<!-- Soon-to-be removed features -->

### Removed

<!-- Removed features -->

## [0.1.7]

### Authors

<!-- GitHub usernames of contributors to this release -->

11/07/2026 PardhavMaradani

### Added

<!-- New added features -->

- Added Vibrational Density of States (VDoS) widget (PR #119)
- Added additional MSD and ACF widget plots in docs (PR #120)

### Fixed

<!-- Bug fixes -->

- Misc fixes (PR #118)
  - Use sqrt of weights for correctness in ACF widget
  - Unset universe in widgets when disconnected
  - Backward compatibility with notebooks prior to cell type changes

## [0.1.6]

### Authors

<!-- GitHub usernames of contributors to this release -->

11/01/2026 PardhavMaradani

### Added

<!-- New added features -->

- Added fallback to regular mem when shared mem not available (PR #106)
- Added weights support for RMSD widget (PR #110)
- Added weights support for ACF widget (PR #112)
- Made reference ts available in a new Universe (PR #113)
- Added Group RMSD widget (PR #114)
- Added Markdown support in Notebook cells (PR #116)
- Added Notebook Import / Export support (PR #117)

## [0.1.5]

### Authors

<!-- GitHub usernames of contributors to this release -->

10/17/2026 PardhavMaradani

### Added

<!-- New added features -->

- Parallelization improvements (PR #93)
- Zero-copy support in BufferedTrajectory (PR #96)
- Added vectorization support for batch mode ACF (PR #102)
- Added vectorization support for batch mode COM distance (PR #103)
- Added vectorization support for batch mode ROG (PR #104)
- Updated Batching and Parallelization documentation (PR #105)

### Fixed

<!-- Bug fixes -->

- Fix parallelization of custom widget class jobs (Issue #94, PR #95)

## [0.1.4]

### Authors

<!-- GitHub usernames of contributors to this release -->

09/19/2026 PardhavMaradani

### Added

<!-- New added features -->

- Speed up of matplotlib plot generation (PR #82)
- Use matplotlib Agg backend for built-in plots (PR #83)
- Added refresh frequency and reset on connect options for plots (PR #84)
- Replaced connect error alert with dialog (PR #85)
- Added refresh frequency config option for 3D view (PR #86)
- Added more client side widget input validations (PR #87)
- Added configurable UI and kernel timeouts (PR #90)

### Changed

<!-- Changes in existing functionality -->

- Switch to micromamba in CI (PR #88)
- Default physical property is now 'position' for ACF widget (PR #89)

## [0.1.3]

### Authors

<!-- GitHub usernames of contributors to this release -->

09/12/2026 PardhavMaradani

### Added

<!-- New added features -->

- Added batch support for ACF widget (PR #75)
- Added reference timestep support (Issue #70, PR #76)
- Added misc fixes (PR #77)
- Refactored tests for robustness (PR #78)
- Added more user facing frontend error handling (PR #80)
- Updated README with supported features (PR #81)

## [0.1.2]

### Authors

<!-- GitHub usernames of contributors to this release -->

09/04/2026 PardhavMaradani

### Added

<!-- New added features -->

- Added 3D view through Mol\* integration (PR #73)

## [0.1.1]

### Authors

<!-- GitHub usernames of contributors to this release -->

08/18/2026 PardhavMaradani

### Fixed

<!-- Bug fixes -->

- Emit widget details on input changes for validations

## [0.1.0]

This is the first minor release to mark the end of the official coding period for the GSoC 2026 [project](https://summerofcode.withgoogle.com/programs/2026/projects/DzTMshtu) that started `mdadash`.

### Authors

<!-- GitHub usernames of contributors to this release -->

08/16/2026 PardhavMaradani

### Added

<!-- New added features -->

- Show output when available on mount of widget details page (PR #69)
  - This shows current output on widget edit even when simulation is paused

## [0.0.9]

### Authors

<!-- GitHub usernames of contributors to this release -->

08/14/2026 PardhavMaradani

### Added

<!-- New added features -->

- Added built-in widgets documentation (PR #63)
- Added batching and parallel support for com distance widget (PR #64)
- Minor widget enhancements (PR #65)
- Added custom widgets documentation (PR #66)
- Added batching and parallelization documentation (PR #67)
- Added Architecture documentation (PR #68)

## [0.0.8]

### Authors

<!-- GitHub usernames of contributors to this release -->

08/09/2026 PardhavMaradani

### Added

<!-- New added features -->

- Added widget for RMSD (PR #56)
- Added widget for Native Contacts (PR #59)
- Added widget for Contacts within cutoff (PR #60)
- Added widget for number of Hydrogen bonds (PR #61)
- Added widget for Helix Analysis (PR #62)

### Fixed

<!-- Bug fixes -->

- Miscellaneous fixes (PR #50)
- Minor UI fixes (PR #51)
- Preset icons issue on Safari

### Changed

<!-- Changes in existing functionality -->

- Changed color theme to MDA colors (PR #58)

## [0.0.7]

### Authors

<!-- GitHub usernames of contributors to this release -->

08/02/2026 PardhavMaradani

### Added

<!-- New added features -->

- Added widget for MSD Analysis (PR #35)
- Added widget for generic Autocorrelation Function (ACF) (PR #37)
- Added config setting for NoJump transformation (PR #38)
- Added widget for custom code (PR #43)
- Added Notebooks support (PR #46)
- Added custom universe setup support (PR #47)
- Added support for auto refresh of widgets when class code changes (PR #48)
- Added support for cloning built-in widget code into Notebooks (PR #49)

### Changed

<!-- Changes in existing functionality -->

- Refactored code between kernel core and widget manager (PR #45)

## [0.0.6]

### Authors

<!-- GitHub usernames of contributors to this release -->

07/12/2026 PardhavMaradani

### Added

<!-- New added features -->

- Added pause support from within widgets (PR #27)
- Added alerts support (PR #29)

### Changed

<!-- Changes in existing functionality -->

- Cleaned up widget invocation (PR #36)

## [0.0.5]

### Authors

<!-- GitHub usernames of contributors to this release -->

07/05/2026 PardhavMaradani

### Added

<!-- New added features -->

- Added persistence support (PR #19)
- Added support for MDA `AnalysisBase`-based classes (PR #21)
- Optimized plot generation to improve performane and reduce memory (PR #25)
- Added widgets for Ramachandran and Janin plots (PR #26)

## [0.0.4]

### Authors

<!-- GitHub usernames of contributors to this release -->

06/28/2026 PardhavMaradani

### Added

<!-- New added features -->

- Added support to duplicate widgets (PR #13)
- Added support for batching and parallelization (PR #15)
- Added support for energy trends (PR #16)

## [0.0.3]

### Authors

<!-- GitHub usernames of contributors to this release -->

06/20/2026 PardhavMaradani

### Added

<!-- New added features -->

- Added basic widget execution framework and energy widgets (PR #8)
- Reduce package size by moving away from mdi/font to mdi/js (PR #9)
- Added support to display imdclient session info (PR #10)
- Added widget inputs support (PR #11)
- Added dashboard grid layout presets (PR #12)

## [0.0.2]

### Authors

<!-- GitHub usernames of contributors to this release -->

06/06/2026 PardhavMaradani

### Added

<!-- New added features -->

- Added overall project structure (PR #3)
- Added async jupyter kernel support (PR #4)
- Added more tests and enabled code coverage (PR #5)
- Added basic connectivity between frontend and backend (PR #6)
