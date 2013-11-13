# Running unit tests
`make check` will run tests


# How to generate your own code-coverage 
 1. Install `lcov` from http://ltp.sourceforge.net/coverage/lcov.php. If you're feeling adventurous, install it from cvs (yes, cvs). Be warned that the cvs version might not work.
 1. `./configure --enable-test-coverage`, or put `ENABLE_TEST_COVERAGE=yes` in your config.options and run `./configure`. It will disable optimization, enable debug, and try to make sure you're not using ccache.
 1. run `make` as usual. g++ will generate `.gcno` files as it compiles each file. It will only contain code that was actually instantiated. Uninstantiated templates will not appear as code.
 1. run `make check`. It will run the tests. As each test runs, it will generate a `.gcda` file. This file contains information about the code that actually ran.
 1. run `make coverage`. It will use lcov to generate html files in the `coverage` dir in the root of the vw source. Inspect that to your heart's content.

# How to use CxxTest
 * CxxTest is the test framework we're using. For a guide, see `thirdparty/cxxtest/docs/guide.html` in the VW distribution. Put the tests in MODULE/tests/TestFilename.h. The build system will generate a cxx file from that when you run make check.
 * Don't output anything to cout or cerr if you can help it. Instead, use the TS_INFO macro available from CxxTest.

# How to write tests 
 1. Don't look too closely at the code coverage.
 1. Don't look too closely at the code coverage. Use the code coverage to figure out places that really need some love, and then ignore the code coverage. Write tests that accurately test the functionality of the class/function in question. Be sure to test some error paths, too. They typically get less testing because they're not hit very often.
 1. If you're testing a template, instantiate it with more than one type. CxxTest doesn't help a lot here, but you can do it yourself by putting the meat of your test function into a templated helper, like so:

        template <typename PixelT>
        static void frobulate_helper() {
            // Etc
        }

        void test_frobulate() {
            frobulate_helper<PixelRGBA<int> >();
            frobulate_helper<PixelRGBA<double> >();
            frobulate_helper<double>();
        }

 1. If you're testing FileIO, there's a helper function (`vw::internal::foreach_ext`) to test every currently-supported file type. Here's a real example:

        #include <vw/FileIO/DiskImageResource.h>
        #include <vw/FileIO/DiskImageResource_internal.h>

        template <class PixelT>
        static void test_extension(string const& fn)
        {
          ImageView<PixelT> img1(1,1), img2;

          try {
            write_image(fn, img1);
            read_image(img2, fn);
          } catch (vw::NoImplErr &e) {
            // this doesn't represent a test failure, just a lack of test coverage
            TS_WARN(string("Failed to test ") + fn + " : " + e.what());
            return;
          }

          TS_ASSERT_EQUALS(img1.cols()        , img2.cols());
          TS_ASSERT_EQUALS(img1.rows()        , img2.rows());
          TS_ASSERT_EQUALS(img1.planes()      , img2.planes());
          TS_ASSERT_EQUALS(img1.channels()    , img2.channels());
          TS_ASSERT_EQUALS(img1.channel_type(), img2.channel_type());
        }

        class TestDiskImageResource : public CxxTest::TestSuite
        {
        public:

          void test_write_read_view() {
            set<string> exclude;
            const char *ex_list[] = {"img", "lbl", "pds", "cub"}; // skip the ro PDS formats
            exclude.insert(ex_list, ex_list+4);

            foreach_ext("rwtest", test_extension<PixelRGB<float> >,   exclude);
            foreach_ext("rwtest", test_extension<PixelRGB<uint8> >,   exclude);
            foreach_ext("rwtest", test_extension<PixelRGBA<uint8> >,  exclude);
            foreach_ext("rwtest", test_extension<PixelGray<uint8> >,  exclude);
            foreach_ext("rwtest", test_extension<PixelGrayA<float> >, exclude);
            foreach_ext("rwtest", test_extension<uint8>,              exclude);
            foreach_ext("rwtest", test_extension<float>,              exclude);
          }

 1. Okay, you've written a bunch of tests. Now, you can look at the code coverage again. Make sure you didn't miss anything. You should aim for >80% of the lines covered, but don't worry too much about the percentage. Just look through the files and make sure the code that wasn't tested isn't core functionality. The function coverage should hopefully be above 90%, but same deal about the percentage.
