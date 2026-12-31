=========
Changelog
=========

2.1.1 (2026-12-31)
==================

* Security: The export view now requires change permission on the exported
  page, placeholder, or plugin. Previously, any staff user could export the
  content of pages they were not allowed to view or edit (CWE-862). Reported
  by Vishal Belbase (@Vishalmbelbase).
* Placeholders that are not attached to an object, such as other users'
  clipboards, can only be exported by superusers.
* The export view rejects inactive users.

2.1.0 (2026-11-12)
==================

* Add browser clipboard copying and importing of plugin trees and placeholders.
* Add transfer modes and a configurable browser clipboard upload-size limit.
* Use a shared versioned JSON format for file and browser transfers, while
  continuing to accept legacy exports.
* Validate plugin data, model fields, related objects, and import permissions;
  roll back failed imports and serialize concurrent clipboard replacements.
* Reject missing related objects before calling import hooks. Hooks run after
  validation and saving and can no longer supply fallbacks for missing objects;
  create or map those objects before importing.
* Expand compatibility coverage for Django 6.x, django CMS 5.1, and newer Python
  versions.

2.0.1 (2025-11-10)
==================

* pre-commit hook updates by @bencipher in https://github.com/django-cms/djangocms-transfer/pull/25
* Update the pks for internal child plugins by @mrbazzan in https://github.com/django-cms/djangocms-transfer/pull/49
* django-cms 5.0 compatibility & restored import callback invocation by @florianschieder in https://github.com/django-cms/djangocms-transfer/pull/46

**New Contributors**

* @bencipher made their first contribution in https://github.com/django-cms/djangocms-transfer/pull/25
* @florianschieder made their first contribution in https://github.com/django-cms/djangocms-transfer/pull/46


2.0.0 (2025-08-09)
==================

* Add support for django CMS 4
* Drop support for django CMS 3.7 - 3.11
* Add support for Django 4.2, 5.0 and 5.1


1.0.2 (2024-02-29)
==================

Changes
-------

* make export filenames a bit more unique by @arneb in https://github.com/django-cms/djangocms-transfer/pull/15
* added customization of export/import data via user defined functions by @wfehr in https://github.com/django-cms/djangocms-transfer/pull/20
* Fix error on export when getting filename by @wfehr in https://github.com/django-cms/djangocms-transfer/pull/33
* Improved testing environment and fixed existing errors by @wfehr in https://github.com/django-cms/djangocms-transfer/pull/35

New Contributors
----------------

* @wfehr made their first contribution in https://github.com/django-cms/djangocms-transfer/pull/20


1.0.1 (2023-03-13)
==================

* Added support for Django 3.2 and 4.1
* Added support for django up to CMS 3.11
* Serializer made configurable through Django setting DJANGO_CMS_TRANSFER_SERIALIZER

1.0.0 (2020-09-02)
==================

* Added support for Django 3.1
* Dropped support for Python 2.7 and Python 3.4
* Dropped support for Django < 2.2


0.3.0 (2020-04-23)
==================

* Added support for Django 3.0
* Added support for Python 3.8


0.2.0 (2019-05-23)
==================

* Added support for Django 2.2 and django CMS 3.7
* Removed support for Django 2.0
* Extended test matrix
* Added isort and adapted imports
* Adapted code base to align with other supported addons


0.1.0 (2018-12-18)
==================

* Public release
