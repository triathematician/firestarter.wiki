# firestarter change log

- **firestarter** [![Maven Central](https://maven-badges.herokuapp.com/maven-central/com.googlecode.blaisemath/firestarter/badge.svg)](https://maven-badges.herokuapp.com/maven-central/com.googlecode.blaisemath/firestarter)

## 1.3.1 (11-May-2016)
- [#105](/triathematician/blaisemath/issues/105) Add optional callback to `PropertySheetDialog` `show` factory methods.

## 1.3.0 (16-Jan-2016)
- In `PropertySheetDialog`, removed constructors in favor of static methods `show` that create the dialog and make it visible in one step.
- Improved appearance of show/hide button in `MPanel`.
- Fix issue with conflicting modalities in nested dialogs.
- Improved way default column widths in property sheets are set.
- Property sheet based on LAF foreground and background colors.
- A few minor code formatting and documentation updates.