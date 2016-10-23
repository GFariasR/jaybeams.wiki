# Unit Test Cases
jaybeams currently implements a unit test infrastructure based on boost, like:

     `BOOST_AUTO_TEST_CASE(offline_feed_statististics_print_csv) {`
       `jb::offline_feed_statistics::config cfg;`
       `jb::offline_feed_statistics stats(cfg);`
       `std::ostringstream header;`
       `stats.print_csv_header(header);`
       `BOOST_CHECK_EQUAL(header.str().substr(0, 5), std::string("Name,"));`
     `// ...`
     `}`

To leverage this framework the plan is:
* clone the classes files ($.cpp, and $.hpp) and their unit test file (ut_$.cpp)
* remove unnecesary test cases, and add the ones to test the new functionality

# Application test: itch5bookdepth
Application is executed using:
* input-file = 02022015.NASDAQ_ITCH50.gz

Minimum verification is:
* an output file with the correct format has to be generated
* from the output, gather the following data
** total number of symbols processed
** total number events (see Requirements) processed
** symbol with more activity
** symbol with highest figure (P50, P99, Max of Book of Depth)
* discuss results with the subject matter expert (Carlos) before initiating pulls (peer reviews)

# Peer Review
Review the changes from the GFariasR::fork to the coryan::Master in the order as follows:
* clone set of files, with no changes other than files names and includes (to make it consistent)
* changes to Order Book class to become Order Book Depth class
* changes to Compute Inside class to become Compute Book Depth class
* changes to Offline Statistics to become Book Depth Statistics class
* changes to itch5 Inside app to become itch5 Book Depth app

[Implementation Plan](https://github.com/GFariasR/jaybeams/wiki/ITCH5-Depth-of-Book-StatisticsProject-Implementation) describes the steps to implement the changes associated to the steps described above