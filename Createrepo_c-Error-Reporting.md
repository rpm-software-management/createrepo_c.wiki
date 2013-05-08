Createrepo_c uses (will be using) [Glib2 error reporting style](https://developer.gnome.org/glib/2.34/glib-Error-Reporting.html).

## Error Domains

* CR_DB_ERROR
* CR_XML_DUMP_PRIMARY_ERROR
* CR_XML_DUMP_FILELISTS_ERROR
* CR_XML_DUMP_OTHER_ERROR

## Error Codes

* (0) CR_OK

## Summary about errors

* Programming errors **are not** reported by GError (createrepo_c lib uses asserts to prevent programming errors).
* NULL could be safely passed instead of GError** for every createrepo_c lib function.
* If an error is reported via GError then output param(s) shoud be empty (e.g. NULL value).
* If GError is used, **it MUST** be initialized to NULL (GError *err = NULL).

## TODO
* Update examples in a Doxygen documentation in header files