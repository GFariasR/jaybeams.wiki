This project is executed inside the github framework and tools. We will start with a fork from the codebase repository: 

>https://github.com/coryan/jaybeams

Issue 
Issue #$1 Implement itch5bookdepth.cpp changes {copy pasted 1.1 into the ticket description}
Issue #$2 Implement book_depth_statistics.$pp changes {copy pasted 1.2 into the ticket description}
Issue #$3 Implement compute_book_depth.$pp changes {copy pasted 1.3 into the ticket description}
Issue #$4 Implement order_book_depth.$pp changes {copy pasted 1.4 into the ticket description}

Note: Issue #$1 will be replaced by the actual issue ticket number (when we know how to create them) before the change is committed.

The execution plan is to start with issue 4, 3, 2, 1 in that order. Not really complicated until we reach the point when we need to test the application. 

So, here a list of the tasks:
Clone a verify: we need to prepare files, classes, unit tests infrastructure, and makefile to start from a known point.
Modify and test order_book_depth


3.1.- Clone and verify
Run itch5inside with a known file (downloaded already)
Save the output -> verify.txt
Clone app and classes needed, including ut_*, rename all of them
Create the new makefile
Make the new itch5bookdepth
Check new ut_ were counted, and passing
Execute itch5bookdepth -> output: bookdepth.txt 
Compare both outputs, should be the same.
If successful, commit the new files to the repo.

3.1.1 Run itch5inside

Using 02022015.NASDAQ_ITCH50 

3.1.2 Save the output

Output : verify.txt

3.1.3 Clone app and classes

Now a list of all the files cloned:

/tools/
itch5inside.cpp -> itch5bookdepth.cpp

/jb/
offline_feed_statistics.hpp -> book_depth_statistics.hpp
offline_feed_statistics.cpp -> book_depth_statistics.cpp
ut_offline_feed_statistics.cpp -> ut_book_depth_statistics.cpp

/jb/itch5/
compute_inside.hpp -> compute_book_depth.hpp
compute_inside.cpp -> compute_book_depth.cpp
ut_compute_inside.cpp -> ut_compute_book_depth.cpp

order_book.hpp -> order_book_depth.hpp
order_book.cpp -> order_book_depth.cpp
ut_order_book.cpp -> ut_order_book_depth.cpp

3.1.4 Create the new makefile

First, we need to update the makefile.am in order to create update makefile (jaybeams uses one makefile only).

The following lines were added to makefile.am

// jb_unit_tests = \
    jb/ut_book_depth_statistics \

// jb_itch5_unit_tests = \
    jb/itch5/ut_order_book_depth \
    jb/itch5/ut_compute_book_depth \

// examples = \
   tools/itch5bookdepth \

// jb_libjb_adir = $(includedir)
// nobase_jb_libjb_a_HEADERS = \
     jb/book_depth_statistics.hpp \

// jb_libjb_a_SOURCES = \
    jb/book_depth_statistics.cpp \

// jb_libitch5_a_SOURCES = \
     jb/itch5/compute_book_depth.cpp \
     jb/itch5/order_book_depth.cpp \

// jb_libitch5_a_HEADERS = \
    jb/itch5/compute_book_depth.hpp \
    jb/itch5/order_book_depth.hpp \

// *** examples ***
    tools_itch5bookdepth_SOURCES = tools/itch5bookdepth.cpp
    tools_itch5bookdepth_LDADD = jb/libitch5.a jb/libjb.a

// *** benchmarks and unit tests *******
   jb_ut_book_depth_statistics_SOURCES = jb/ut_book_depth_statistics.cpp
   jb_ut_book_depth_statistics_CPPFLAGS = $(UT_CPPFLAGS)  -DBOOST_TEST_MODULE=jb_ut_book_depth_statistics
  jb_ut_book_depth_statistics_LDADD = $(jb_ut_libs)

// *** itch5 unit tests ****
  jb_itch5_ut_compute_book_depth_SOURCES = jb/itch5/ut_compute_book_depth.cpp
  jb_itch5_ut_compute_book_depth_CPPFLAGS = $(UT_CPPFLAGS) -DBOOST_TEST_MODULE=jb_itch5_ut_compute_book_depth
  jb_itch5_ut_compute_book_depth_LDADD = $(jb_ut_itch5_libs)

  jb_itch5_ut_order_book_depth_SOURCES = jb/itch5/ut_order_book_depth.cpp
  jb_itch5_ut_order_book_depth_CPPFLAGS = $(UT_CPPFLAGS) -DBOOST_TEST_MODULE=jb_itch5_ut_order_book_depth
  jb_itch5_ut_order_book_depth_LDADD = $(jb_ut_itch5_libs)

****************

With all those changes done, we can now regenerate the makefile file:
./bootstrap
./configure --with-boost-libdir=/usr/lib/x86_64-linux-gnu

Result:
…..
checking that generated files are newer than configure... done
configure: creating ./config.status
config.status: creating Makefile
config.status: creating jb/jb-config.hpp
config.status: jb/jb-config.hpp is unchanged
config.status: executing depfiles commands

Now, check the new makefile to verify the building instructions were added.
Seems correct, our lines are there, like:
   jb/itch5/compute_book_depth.$(OBJEXT) \

3.1.5.- Make the new app:itch5bookdepth

First, all the files have to be modified to reference the new classes (files listed on 3.1.3).

Now, we can make a new app:
   make -j 4 check

…. And of course, after fixing a “couple of” issues…

Well…. 
   sudo make -j 4 check (aggg)

3.1.6.- Unit Test Summary

==================================================================
Testsuite summary for JayBeams 0.1
===============================================================# TOTAL: 63
# PASS:  63
# SKIP:  0
# XFAIL: 0
# FAIL:  0
# XPASS: 0
# ERROR: 0

Only 3 more tests? …. Apparently is the TSR is per class, so now we have 3 more classe. 

Anyway, the new app itch5bookdepth is generated.

3.1.7.- Execute itch5bookdepth

Output -> bookdepth.txt
… working, time for a coffee, last time inside execution took 1,299 seconds… 

… so back after 1,500 seconds.

And the output exists (so far so good)

3.1.8.- Compare results

Now we can compare verify.txt (previous execution of itch5 inside) with bookdepth.txt

Compare size:
verify.txt size: 9,688,691,441 bytes
bookdepth.txt size: 9,688,691,441 bytes

Compare files:
cmp verify.txt bookdepth.txt

<- empty! the y are the same output

3.1.9.- Commit new files to repo
Files *.cpp, *.hpp are added to the repo.
makefile.am is updated

git status -uno:
    Changes to be committed:
    modified:   Makefile.am
    new file:   jb/book_depth_statistics.cpp
    new file:   jb/book_depth_statistics.hpp
    new file:   jb/itch5/compute_book_depth.cpp
    new file:   jb/itch5/compute_book_depth.hpp
    new file:   jb/itch5/order_book_depth.cpp
    new file:   jb/itch5/order_book_depth.hpp
    new file:   jb/itch5/ut_compute_book_depth.cpp
    new file:   jb/itch5/ut_order_book_depth.cpp
    new file:   jb/ut_book_depth_statistics.cpp
    new file:   tools/itch5bookdepth.cpp

git commit -m "New files preparation. See 3.1 Clone and verify, on Project document"

git push

3.2.- Modify and test order_book_depth

Changes made
New tests added

git status -uno
git commit -a “Adding book_depth_ and returning true in all events”
git push

3.3.- Modify and test compute_book_depth

Changes made
New tests added

git status -uno
git commit -a “Changing callback to handle book_depth”
git push

3.4.- Modify and test book_depth_statistics

Changes made
typedef histogram<integer_range_binning<unsigned long int>> book_depth_histogram_t;
// no more than this value is recorded per nanosecond:    jb::config_attribute<config,unsigned long int> max_book_depth;
New tests added

git status -uno
git commit -a “”
git push

3.5.- Make and run the app itch5bookdepth

...Itch5bookdepth is running

3.6.- Clean the code
 
done

3.7.- Pull the change

Ask Carlos to remove privileges
