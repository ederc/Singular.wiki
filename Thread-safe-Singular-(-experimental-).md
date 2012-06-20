There is an experimental way to get a thread-safe Singular. Note that due to a non-optimized memory manager the single-threaded performance of Singular declines quite a lot.

1. First you need to clone the Singular repository:<br>
`git clone https://ederc@github.com/ederc/Sources.git <dir1>`<br>
`cd <dir1>`

2. You checkout out the branch `tc` ( this branch has some less debugging output in the Singular kernel in order to make Singular work with any malloc you want ):<br>
`git co origin/tc`<br>
`git co -b tc`

3. Then you build your Singular:<br>
`./configure`<br>
`make install`

4. Next you clone the tsalloc repository and make the corresponding files for exchanging omalloc:<br>
`git clone https://ederc@github.com/ederc/tsalloc.git <dir2>`<br>
`cd <dir2>`<br>
`make`

5. Afterwards you need to exchange the following files:<br>
`<dir2>/omalloc.h` => `<dir1>/omalloc/omalloc.h`<br>
`<dir2>/omalloc.h` => `<dir1>/<architecture/include/omalloc.h`<br>
`<dir2>/libomalloc_ndebug.a` => `<dir1>/omalloc/libomalloc_ndebug.a`<br>
`<dir2>/libomalloc_ndebug.a` => `<dir1>/<architecture/lib/libomalloc_ndebug.a`

6. Rebuild the subdirectories of Singular using omalloc ( but do NOT rebuild the omalloc folder! ):<br>
`cd <dir1>`<br>
`cd kernel; make clean; make install`<br>
`cd factory; make clean; make install`<br>
`cd libfac; make clean; make install`<br>
`cd Singular; make clean; make install`

7. Now Singular uses your system's malloc for all allocations and frees.

NOTE: If you want to use any other malloc in Singular you should also do these steps, but in step (5) and step (6) you need to possibly adjust the corresponding Makefile by linking against your specific malloc.