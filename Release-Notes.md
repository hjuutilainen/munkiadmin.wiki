### MunkiAdmin 0.2.11
Released 2013-01-28
* New pkginfo "assimilator" functionality which allows copying properties from one pkginfo to another. (Right-click a pkginfo to open the assimilator window).
* Support for installable_condition pkginfo key
* Support for subdirectories in manifests directory
* Improved logic for determining which pkginfos and manifests are edited
* Added new preferences for importing
* Disabled debug logging by default (for new MunkiAdmin installs)
* Reloading a repository is now a lot faster
* Manifest selection window now correctly remembers the previous search predicate
* Added a new menu item for revealing the installer item in Finder
* Path controls in package view now show the selected component in Finder


### MunkiAdmin 0.2.10
Released 2012-10-23
* Support for installcheck_script and uninstallcheck_script keys
* Pkginfo name field is now selectable but not editable
* Pkginfo files of type nopkg should be displayed correctly
* Changed installer type text field to combo box. It should now autocomplete accepted types.
* More robust handling of the deprecated forced_install and forced_uninstall keys.
* Added some new OS version templates for minimum and maximum OS version fields


### MunkiAdmin 0.2.9
Released 2012-08-31
* Added support for destination_item in items_to_copy dictionary
* Added support for optional key in receipts
* Fixed a bug that caused a crash when running on Mac OS X 10.6
* MunkiAdmin now displays alerts if munkitools are not installed (instead of just logging errors).
* New icons for main window toolbar (from Glyphish Pro)
* All graphics updated to support retina displays
* Improvements for selecting pkginfo items for manifest
* Tool tips for toolbar buttons
* Creating new manifests writes them to disk immediately
* Improved key checking when writing manifests to disk


### MunkiAdmin 0.2.8
Released 2012-07-12
* Signed with a Developer ID to support Gatekeeper
* Added support for storing admin notes in pkginfo files
* Added support for minimum_munki_version key in pkginfo files
* Changes to the package import workflow.
* The search field in pkginfo list now searches admin notes by default
* Moved the minimum and maximum OS version fields to Requirements tab
* Changed the minimum and maximum OS version text fields to NSComboBoxes with autocomplete for common versions

### MunkiAdmin 0.2.7
Released 2012-04-26
* Updated data model files with mogenerator version 1.26
* Fixed binding issues in pkginfo editor
* Added requires and supported_architectures to pkginfo import workflow
* Creating a new pkginfo matches new values from existing pkginfos. Full list includes description, display_name, blocking_applications, maximum_os_version, minimum_os_version, pre_ and post (un)install scripts, unattended_install, unattended_uninstall, uninstall_method, uninstall_script and uninstaller_item_location