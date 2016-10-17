We use the [Travis](https://travis-ci.org/) framework ([docs](https://docs.travis-ci.com/)), for automated testing of the SolarTherm code. Travis configuration is set up in `.travis.yml`, which specifies the steps to set up OpenModelica, Python 2.7 etc on a Ubuntu 12.04 virtual machine ('precise' -- we want to  update this to 16.04 ASAP), then to compile and install our SolarTherm code and finally to test it.

The Travis configturation `.travis.yml` specifies `ctest -V` as the command that actually runs the tests, once everything is built/installed (read more about [testing with CTest](https://cmake.org/Wiki/CMake/Testing_With_CTest))

Tests are defined in `tests/CMakeLists.txt`, which in turn calls on just one test which is called `TestSolarTherm` and is run using  `./run_tests`. This command in turn runs tests/run_tests, which is a [Bash script](http://tldp.org/HOWTO/Bash-Prog-Intro-HOWTO.html) that runs `python -m unittest` followed by a list of the filename stems of all the `*.py` files in the `tests/` directory (read more about the [Python `unittest` framework](https://docs.python.org/2/library/unittest.html)).

The various Python scripts in the `tests` directory make use of our Python automation-of-Modelica modules eg `simulation`, `postproc` etc, in `src/python/scripts`. These modules and classes make it fairly nice and easy to load and run Modelica models and check what the results are (although further improvements are definitely possible, eg automated generation of result `.mat` filename, perhaps).

There are also various Modelica files in this tests directory; these files are referenced by corresponding Python test scripts eg `TestOptimisation.mo` is called by `TestOptimisation.py`.

Travis tests are run automatically when changes are committed to the SolarTherm code. The results are reported to [our Gitter feed](https://gitter.im/SolarTherm/SolarTherm) as well as via the small badge on our [main page](https://github.com/SolarTherm/SolarTherm) on Github.