## Header files (APIs) for date and time manipulation

* ``<time.h>``
* ``<sys/time.h>``
* ``<sys/timeb.h>``

## Useful function

* [ftime()](http://linux.die.net/man/3/ftime)
 * Returns the current time as seconds and milliseconds since the Epoch.
 * Use time() and gettimeofday() intead.
 * **Deprecated**
* [gettimeofday()](http://linux.die.net/man/2/gettimeofday)
 * Gets the time as well as a timezone.
* [strftime()](http://linux.die.net/man/3/strftime)
 * Format date and time.