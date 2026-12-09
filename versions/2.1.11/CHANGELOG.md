# Titanworks Bazna Cijena 2.1.11

* Fix: activation supports the 767-byte InnoDB index limit and verifies all five tables before recording the schema version.
* Privacy: pending CSV imports use private temporary storage outside the web roots. Upload an unfinished preview again after upgrading.
* On Windows, set WP_TEMP_DIR to a non-public directory with access restricted to the WordPress PHP service account before using CSV imports.

Package SHA-256: f33d02015e2df28376ac290cac1424b4b8a95892c0d853d874fa6d0c62b53e9f
