# Titanworks Bazna Cijena 2.1.12

* Fix: activation no longer redirects. It shows a one-time setup-guide notice on the Plugins screen and lets WordPress rebuild the rewrite rules on the next request. Activating in the 15 minutes before the deadline still queues that day's price list through WP-Cron.
* Fix: unsupported PHP or WordPress versions are explained instead of failing. Without the PHP xmlwriter extension, CSV lists are still published, older XML lists are retired, the Compliance check expects CSV only and `wp bazna-cijena generate --format=xml` reports an error.
* Privacy: pending CSV imports are kept in a protected folder under the uploads directory (deny-all guard files, unguessable names, deleted after import). Files left in the 2.1.11 temp folder are purged.
* Admin: the datepicker theme and busy state only apply to the plugin's own fields.
* Fix: the public price-list and archive pages no longer trigger "Theme without header.php" deprecation notices on block themes; they render the theme's header and footer template parts.

Package SHA-256: f63ed291030cb82f26166d211df2db9839571800c3a10d44ad3c8ee06b5a4894
