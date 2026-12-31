moodle-tool_coursefields
========================

Changes
-------

### Unreleased

* 2026-12-31 - Align README.md and SECURITY.md with our organization's revised documentation standards.

### v5.3-r3

* 2026-11-15 - Improvement: Do not load the whole course list of the category during the web request for site admins anymore when checking if courses will be skipped, as site admins are allowed to edit all courses anyway.
* 2026-11-15 - Bugfix: The adhoc task failed and was retried as a whole if a course was deleted while the task was running. Now, such a course is skipped with a trace message.
* 2026-11-15 - Bugfix: The adhoc task failed and was retried again and again if the category was deleted or hidden from the user after the task was queued. Now, the task exits cleanly with a trace message in this case.

### v5.3-r2

* 2026-11-03 - Improvement: Do not update a course if no field value is changed for this course (e.g. if all fields are set to "Only if empty" and already have a value). This avoids needless course_updated events, changed modification times and cache purges.
* 2026-11-02 - Bugfix: The form did not run the validation of the custom field types (e.g. maximum length of text fields, value range of number fields, date range of date fields) and discarded all form rules. Now, only the required rules of the custom fields are removed from the form and the validation of the custom field types is run for all fields which are set.
* 2026-11-02 - Improvement: Require login and capability before the category is resolved on the index page.
* 2026-11-02 - Bugfix: The adhoc task ran as admin and thereby bypassed the per-course permission checks. It is now run as the user who queued it, so courses which this user is not allowed to edit (moodle/course:update) as well as locked fields which this user is not allowed to change (moodle/course:changelockedcustomfields) are skipped. Hidden courses which this user cannot see are skipped as well. The confirmation message now tells the user if courses will be skipped, including hidden courses which this user cannot see.

### v5.3-r1

* 2026-10-05 - Prepare compatibility for Moodle 5.3.

### v5.2-r3

* 2026-10-20 - Bugfix: Required select fields could be set to an empty value despite form validation, resolves #8

### v5.2-r2

* 2026-07-29 - Bugfix: The plugin was not able to overwrite fields which are configured to be invisible, resolves #7

### v5.2-r1

* 2026-04-20 - Prepare compatibility for Moodle 5.2.

### v5.1-r2

* 2026-02-15 - Improvement: Add option to clear existing field values.
* 2026-02-15 - Improvement: Remove the possibility to overwrite unique fields and to clear required fields for the sake of error prevention.
* 2026-02-15 - Improvement: Add mtrace messages to the ad-hoc task output.
* 2026-02-15 - Improvement: Add options to only update empty fields, resolves #5

### v5.1-r1

* 2025-10-26 - Prepare compatibility for Moodle 5.1.

### v5.0-r2

* 2025-10-15 - Make codechecker happy again
* 2025-10-15 - Tests: Switch Github actions workflows to reusable workflows by Moodle an Hochschulen e.V.

### v5.0-r1

* 2025-04-14 - Prepare compatibility for Moodle 5.0.

### v4.5-r1

* 2024-10-14 - Upgrade: Adopt changes from MDL-82183 and use new \core\output\pix_icon class
* 2024-10-14 - Upgrade: Adopt changes from MDL-81960 and use new \core\url class
* 2024-10-07 - Prepare compatibility for Moodle 4.5.

### v4.4-r2

* 2024-10-28 - Improvement: Use get_string() instead of lang_string class in index.php

### v4.4-r1

* 2024-08-24 - Development: Rename master branch to main, please update your clones.
* 2024-08-20 - Prepare compatibility for Moodle 4.4.

### v4.3-r2

* 2024-08-11 - Add section for scheduled tasks to README
* 2024-08-11 - Updated Moodle Plugin CI to latest upstream recommendations

### v4.3-r1

* 2023-10-20 - Prepare compatibility for Moodle 4.3.

### v4.2-r1

* 2023-09-01 - Prepare compatibility for Moodle 4.2.

### v4.1-r2

* 2023-10-14 - Add automated release to moodle.org/plugins
* 2023-10-14 - Make codechecker happy again
* 2023-10-10 - Updated Moodle Plugin CI to latest upstream recommendations
* 2023-04-30 - Tests: Updated Moodle Plugin CI to use PHP 8.1 and Postgres 13 from Moodle 4.1 on.

### v4.1-r1

* 2023-01-21 - Prepare compatibility for Moodle 4.1.
* 2023-03-11 - Make codechecker happy again
* 2022-11-28 - Updated Moodle Plugin CI to latest upstream recommendations

### v4.0-r1

* 2022-07-12 - Fix Behat tests which broke with Moodle 4.0.
* 2022-07-12 - Prepare compatibility for Moodle 4.0.

### v3.11-r4

* 2022-07-10 - Add Visual checks section to UPGRADE.md
* 2022-07-10 - Add Capabilities section to README.md

### v3.11-r3

* 2022-06-26 - Make codechecker happy again
* 2022-06-26 - Updated Moodle Plugin CI to latest upstream recommendations
* 2022-06-26 - Add UPGRADE.md as internal upgrade documentation
* 2022-06-26 - Update maintainers and copyrights in README.md.

### v3.11-r2

* 2021-07-16 - Amend uncommited changes.

### v3.11-r1

* 2021-06-13 - Prepare compatibility for Moodle 3.11.
* 2021-02-05 - Move Moodle Plugin CI from Travis CI to Github actions

### v3.10-r1

* 2021-01-09 - Prepare compatibility for Moodle 3.10.
* 2021-01-06 - Change in Moodle release support:
               For the time being, this plugin is maintained for the most recent LTS release of Moodle as well as the most recent major release of Moodle.
               Bugfixes are backported to the LTS release. However, new features and improvements are not necessarily backported to the LTS release.
* 2021-01-06 - Improvement: Declare which major stable version of Moodle this plugin supports (see MDL-59562 for details).

### v3.9-r2

* 2020-09-28 - Remove hardcoded admin directory in paths.

### v3.9-r1

* 2020-09-01 - Fixed Behat errors caused by implode function in PHP version 7.4.
* 2020-09-01 - Prepare compatibility for Moodle 3.9.

### v3.8-r1

* 2020-02-14 - Prepare compatibility for Moodle 3.8.

### v3.7-r2

* 2020-01-13 - Improvement: Remove an unneeded string from the language pack.
* 2020-01-13 - Improvement: Only add the category navigation node if there are existing course fields.

### v3.7-r1

* 2019-10-17 - Initial version.
