This project is executed inside the github framework and tools. We will start with a fork from the codebase repository: 

>https://github.com/coryan/jaybeams

The following is the list of main tasks part of the project implementation:
* Clone files, update makefile, and run basic verification
* Implement order_book_depth.$pp changes
* Implement compute_book_depth.$pp changes
* Implement book_depth_statistics.$pp changes
* Implement itch5bookdepth.cpp changes

## Clone files, update makefile, and run basic verification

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

## Implement order_book_depth.$pp changes

* Changes made as documented on the [[design|ITCH5 Depth of Book StatisticsProject Design]]

> git status -uno      
> git commit -a “Adding book_depth_ and returning true in all events”       
> git push      

## Implement compute_book_depth.$pp changes

* Changes made as documented on the [[design|ITCH5 Depth of Book StatisticsProject Design]]

> git status -uno       
> git commit -a “Changing callback to handle book_depth”       
> git push       

## Implement book_depth_statistics.$pp changes

* Changes made as documented on the [[design|ITCH5 Depth of Book StatisticsProject Design]]

> git status -uno       
> git commit -a “add new histogram, samples bookdepth”           
> git push       

## Implement itch5bookdepth changes

* Changes made as documented on the [[design|ITCH5 Depth of Book StatisticsProject Design]]

> git status -uno       
> git commit -a “fix memory size problem std::bad_alloc, minor cosmetics, first attemp to pull to the trunk”           
> git push       
