# ITCH5 Depth of Book StatisticsProject

The project is to create a new program, based on 

https://github.com/coryan/jaybeams/blob/master/tools/itch5stats.cpp

that generates statistics about depth of book.  What is the maximum number of levels across all symbols?  What is the p95 of depth?  The median?  What about per-symbol, what is the maximum for each symbol?  The p95 for each symbol?

See https://github.com/coryan/jaybeams/issues/20 for requirements

# Design
## Main Program

Name =  /jaybeams/tools/itch5bookdepth.cpp (copied from: */itch5inside.cpp)

main()
// Same structure, the callback (lambda cb) will capture as follows instead:
{
      jb::itch5::compute_book_depth::time_point recv_ts,
      jb::itch5::message_header const& header,
      jb::itch5::stock_t const& stock,
            jb::itch5::compute_book_depth::book_depth_t dob);
//…
    out << header.timestamp.ts.count()
        << " " << header.stock_locate
        << " " << stock
            << “ “ << dob
        << "\n";
//..
}

config :-> this class is modified to use book_depth_statistics instead of offline_feed_statistics
The rest of the members are the same, including the flag to enable symbol stats.
 
## book_depth_statistics

Name = /jaybeams/jb/book_depth_statistic.$pp (copied from */offline_feed_statistic.$pp)

book_depth_statistics :-> handles the new histogram : range 0..unsigned long int, binning by default if any. We use the same config value to enable per symbol calculations (config::enable_symbol_stats). 

The new class has to be modified to remove the calculations that are not needed (related to the inside calculation). 
The first change is to remove the inside stats histograms and add the new one to keep book_depth value:
typedef histogram<integer_range_binning<book_depth_t>> book_depth_histogram_t;
... 
book_depth_histogram_t book_depth_;

Additionally the print members (like print_csv_header, print_csv, etc.) have to be updated.

Config has to handle one limit only:

$$ compute_book_depth

Name = /jaybeams/jb/itch5/compute_book_depth.$pp (copied from */compute_inside.$pp)

compute_book_depth -> we need the class order_book to trigger when an event occurs. 

This class implements the order book, and security book. Defines the order_data structure as well.

There are two changes needed in this new class:
1.- Name convention: some local variables (like bool changed_inside) need to be changed to facilitate maintainability (until all this is refactored)
2.- The order_book::callback type has to be modified. Does not return the BBO anymore. Returns the book_depth instead

## order_book_depth

Name = jaybeams/jb/itch5/order_book_depth.$pp (copied from */order_book.$pp)

Per Req4, a new sample is push every time a new event is received. To do so, Class order_book requires minor modifications (currently calls the callback on inside changes only).

In addition order_book has to be extended to handle the book_depth_ as: all the prices that the market is willing to sell or buy a particular symbol. Currently order_book handles the buys and sells (map with price, quantity > 0). Therefore, the book_depth_ is as easy as compute {size of buys + size of sells}. 

Instead of doing the computation every time, order_book_depth will have a member to accumulate that value. Each time there is a successful insert or remove from the book (buys or sells) the variable will increment (++) or decrement (--) accordingly. This is much faster than (+) and occurs only when needed. Unsigned int long should suffice to keep this value.

Now, book_depth_ is captured by const reference “[&] foo(type_t const&) into the Lambda expression. Therefore, as long as it is possible to reference it from compute_book_depth (the one actually executing the callback) we are implementing an efficient solution (from performance perspective). 

order_book_depth will make have a public member to return a reference to book_depth_

book_depth_t& order_book_depth::get_book_depth() {return book_depth_;};