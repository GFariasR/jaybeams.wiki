This project is executed inside the github framework and tools. We will start with a fork from the codebase repository: 

>https://github.com/coryan/jaybeams

The following is the list of issues (chronological order) that will be associated to the pull requests
* Clone files, update makefile, and run basic verification: [Issue]() 
* Issue #$1 Implement itch5bookdepth.cpp changes {copy pasted 1.1 into the ticket description}
* Issue #$2 Implement book_depth_statistics.$pp changes {copy pasted 1.2 into the ticket description}
* Issue #$3 Implement compute_book_depth.$pp changes {copy pasted 1.3 into the ticket description}
* Issue #$4 Implement order_book_depth.$pp changes {copy pasted 1.4 into the ticket description}

## Clone files, update makefile, and run basic verification


git commit -m "New files preparation. See 3.1 Clone and verify, on Project document"

git push


### Clones files

The following files are cloned:
* /tools/
 * itch5inside.cpp -> itch5bookdepth.cpp
* /jb/
 * offline_feed_statistics.hpp -> book_depth_statistics.hpp
 * offline_feed_statistics.cpp -> book_depth_statistics.cpp
 * ut_offline_feed_statistics.cpp -> ut_book_depth_statistics.cpp
* /jb/itch5/
 * compute_inside.hpp -> compute_book_depth.hpp
 * compute_inside.cpp -> compute_book_depth.cpp
 * ut_compute_inside.cpp -> ut_compute_book_depth.cpp
 * order_book.hpp -> order_book_depth.hpp
 * order_book.cpp -> order_book_depth.cpp
 * ut_order_book.cpp -> ut_order_book_depth.cpp

include file names are updated as part of this step

### Update makefile

First, we need to update the makefile.am in order to create update makefile (jaybeams uses one makefile only).

The following lines are added to makefile.am

       // ...
       // jb_unit_tests = \
           jb/ut_book_depth_statistics \
       // ...
       // jb_itch5_unit_tests = \
           jb/itch5/ut_order_book_depth \
           jb/itch5/ut_compute_book_depth \
       // ...
       // examples = \
          tools/itch5bookdepth \
       // ...
       // jb_libjb_adir = $(includedir)
       // nobase_jb_libjb_a_HEADERS = \
            jb/book_depth_statistics.hpp \
       // ...
       // jb_libjb_a_SOURCES = \
           jb/book_depth_statistics.cpp \
       // ...
       // jb_libitch5_a_SOURCES = \
            jb/itch5/compute_book_depth.cpp \
            jb/itch5/order_book_depth.cpp \
       // ...
       // jb_libitch5_a_HEADERS = \
           jb/itch5/compute_book_depth.hpp \
           jb/itch5/order_book_depth.hpp \
       // ...
       // *** examples ***
       // ...
           tools_itch5bookdepth_SOURCES = tools/itch5bookdepth.cpp
           tools_itch5bookdepth_LDADD = jb/libitch5.a jb/libjb.a
       // ...
       // *** benchmarks and unit tests *******
       // ...
          jb_ut_book_depth_statistics_SOURCES = jb/ut_book_depth_statistics.cpp
          jb_ut_book_depth_statistics_CPPFLAGS = $(UT_CPPFLAGS)  -DBOOST_TEST_MODULE=jb_ut_book_depth_statistics
          jb_ut_book_depth_statistics_LDADD = $(jb_ut_libs)
       // ...
       // *** itch5 unit tests ****
       // ...
         jb_itch5_ut_compute_book_depth_SOURCES = jb/itch5/ut_compute_book_depth.cpp
         jb_itch5_ut_compute_book_depth_CPPFLAGS = $(UT_CPPFLAGS) -DBOOST_TEST_MODULE=jb_itch5_ut_compute_book_depth
         jb_itch5_ut_compute_book_depth_LDADD = $(jb_ut_itch5_libs)
       // ...
         jb_itch5_ut_order_book_depth_SOURCES = jb/itch5/ut_order_book_depth.cpp
         jb_itch5_ut_order_book_depth_CPPFLAGS = $(UT_CPPFLAGS) -DBOOST_TEST_MODULE=jb_itch5_ut_order_book_depth
         jb_itch5_ut_order_book_depth_LDADD = $(jb_ut_itch5_libs)
       // ...

After that, the new makefile is regenerated

> ./bootstrap    
> ./configure --with-boost-libdir=/usr/lib/x86_64-linux-gnu

The new make file generates a new example app called itch5bookdepth

> make -j 4 check

The output confirms 3 classes are added to the testing battery, and successfully tested

> ==================================================================
> Testsuite summary for JayBeams 0.1
> ===============================================================    
> \#TOTAL: 63    
> \#PASS:  63    
> \#SKIP:  0    
> \#XFAIL: 0    
> \#FAIL:  0    
> \#XPASS: 0    
> \#ERROR: 0    

### Run basic verification

The expected itch5bookdepth app behavior is the very same one than the existing tested itch5inside. Therefore we run both app with the same input file and compare the output files byte by byte

> ./itch5inside --input-file=02022015.NASDAQ_ITCH50.gz --output-file=inside_out.txt
> ./itch5bookdepth --input-file=02022015.NASDAQ_ITCH50.gz --output-file=book_depth_out.txt
> cmp inside_out.txt book_depth_out.txt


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
