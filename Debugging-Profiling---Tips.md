### Tools

* [Valgrind](http://valgrind.org/) - Holy grail of debugging :)
* [Valgrind Massif](http://valgrind.org/docs/manual/ms-manual.html) - Heap profiler
* [GooglePerformanceTools (gperftools)](http://code.google.com/p/gperftools/wiki/GooglePerformanceTools) - Fast, multi-threaded malloc() and nifty performance analysis tools

### Additional compilation options

For example for gperftools use:

    cmake -DCMAKE_BUILD_TYPE:STRING=DEBUG -DCMAKE_C_FLAGS:STRING=" -ltcmalloc -lprofiler " ..

## Quick howto

### Valgrind

    valgrind ./program

If the program uses Glib2 library, there can be a lot of false positives. So use the command instead:

    G_SLICE=always-malloc G_DEBUG=gc-friendly valgrind ./program

**Tip:** Add this line to your ``~/.bashrc``: ``alias gvalgrind='G_SLICE=always-malloc G_DEBUG=gc-friendly valgrind'`` and use ``gvalgrind`` instead of ``valgrind``.

