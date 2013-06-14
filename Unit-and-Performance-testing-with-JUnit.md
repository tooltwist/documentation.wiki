JUnit tests are used to test Java classes. They can be run from Eclipse, and are also run automatically from Maven. We have JUnit included in the default ToolTwist Workbench install.

When using Maven, the source code for Java packages and classes are usually located under `src/main/java`. JUnit tests to test those class is then stored under `src/tests/java`.

A JUnit source file contains one or more tests, each of which will return a pass or a fail. Annotations in the code specify methods to be called as tests, and methods to be called prior to and after those tests.


## Unit Testing
Unit tests should be used where possible to check the code works correctly, without the need for manual intervention. It is particularly important for testing:

* code that lies off the normal path of execution.
* code that is liable to break due to it's dependencies on other parts of the application.




## Performance Testing
A great tool for testing is [JUnitBenchmarks](http://labs.carrotsearch.com/junit-benchmarks.html) from CarrotSearch. This tool runs as a standard JUnit test, but runs the tests multiple times and produces pretty graphs with the results. Here's a basic example, but look at the documentation for full details.

    import com.carrotsearch.junitbenchmarks.AbstractBenchmark;
    import com.carrotsearch.junitbenchmarks.BenchmarkOptions;
    import com.carrotsearch.junitbenchmarks.annotation.BenchmarkMethodChart;
    ...
    
    @AxisRange(min = 0, max = 1)
    @BenchmarkMethodChart(filePrefix = "jsonToXml-test")
    public class Check_JsonToXml extends AbstractBenchmark {
    	    
        private static final int NUM_ROUNDS = 100;
    	private static final int NUM_WARMUPS = 5;
    	private static final int ITERATIONS = 10;
    
    	@BeforeClass
        public static void setUpBeforeClass() throws Exception {
            ...
        }
    
        @AfterClass
        public static void tearDownAfterClass() throws Exception {
            ...
        }
    
        @Before
        public void setUp() throws Exception {
        }
    
        @After
        public void tearDown() throws Exception {
        }
    
        @BenchmarkOptions(benchmarkRounds = NUM_ROUNDS, warmupRounds = NUM_WARMUPS)
        @Test
        public void thisIsMyFirstTest() throws IOException {
            ...
        }
    
        @BenchmarkOptions(benchmarkRounds = NUM_ROUNDS, warmupRounds = NUM_WARMUPS)
        @Test
        public void thisIsMySecondTest() throws IOException {
            ...
        }
    }


These benchmarks save their results in a database, and produce graph files, as defined by the `@BenchmarkMethodChart(filePrefix = "jsonToXml-test")` line.



## Links
http://junit.org
http://labs.carrotsearch.com/junit-benchmarks.html
https://github.com/carrotsearch/junit-benchmarks
--