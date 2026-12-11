## 3.3.0

* Import Material widgets from `package:material_ui` instead of the deprecated `package:flutter/material.dart`. Static analysis no longer reports a deprecated import in every library file.
* Require Dart 3.13 and Flutter 3.47 or later, the first releases that support `material_ui`.

## 3.2.0

* `VTextBox` can autofocus and show `prefixText` inside the field.
* `VCard` can be tapped, and accepts margin, color, radius, and shadow. Untapped cards keep the theme radius and surface color.

## 3.1.0

* Update `image_cropper` to the current release.
* Remove `desktop_drop`. It cannot resolve alongside current `file_selector`, which kept the pub.dev dependency score at 150. Web drag-and-drop still uses `flutter_dropzone`. Other platforms pick files with the upload button.

## 3.0.1

* Point the package repository and issue tracker at GitHub.

## 3.0.0

* Add success, warning, and info color tokens, and a shared `VIntentColors` palette.
* Add `VIntent.info`. Existing exhaustive switches on `VIntent` need an `info` branch.
* Success and warning buttons now use dedicated status colors.
* `buildTheme` applies input, button, card, dialog, snack bar, chip, and tooltip themes.
* Add alert, banner, toast, dialog, badge, tabs, pagination, breadcrumbs, popover, tooltip, progress, skeleton, empty state, bar chart, and `VTextFormField`.
* `VFilterableTable` filters rows by visible text and shows an empty message.
* Buttons expose semantics, tooltips, and a loading announcement.
* Add widget tests for theme, buttons, feedback, navigation, tables, and forms.

## 0.0.1

* Initial intuitive ui components.

## 0.0.2
* Clean up


## 1.0.0
* Add documentation comment
* Refactor deprecated method references

## 1.0.1
* Add autosizer component
* Add default global component height

## 1.0.2
* Refine file picker component

## 1.0.3
* Add color override option

## 2.0.0
* Add dark mode
* Add example playground

## 2.0.1
* Update readmes

## 2.1.0
* Add live component playground

## 2.1.1
* Update docs

## 2.1.2
* Update docs

## 2.1.3
* Add color picker for in UI playground

## 2.1.4
* Playground improvements
