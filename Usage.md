This page provides a quick overview. For complete details look at the demo 
of this tool in `./src/jUnitXmlReporter/Main.java` and the classes in
`./src/usageDemoClasses`.

The general approach of this tool is to generate report messages in the classes performing
the tests (the subjects) and collect them in a separate class (the observer) upon notification. 
When creating the final report file, the appropriate XML tags from these test results will be
created and written in the report.

There are some classes already prepared for quick usage. To get the tests up and running
just follow these steps:

* prepare a class to test
* set up a testing class
* create an observer instance 
* register the observer with the testing class
* run the test
* create a report file

### prepare a class to test

If you choose to use the provided default implementations of the observer and subject classes, 
implement the `ReportedClass` interface in the class to be tested. This step is necessary to assure your 
tested class can be identified by some id. 
If you can't change the class to test, you can use the Decorator Pattern,
and delegate anything identifying like a file name or any other identifying value
from your class to test to the interface method `getId()`. This is the name the testsuite
will get in the report later on. So if you have multiple tests to run on the same class,
these testcases will be in the proper testsuite in the report.

### setup a testing class

The easiest way is to extend `DefaultReportSubject`,
declare a default constructor taking the class to run the test on and a name for the testcase,
which will appear in the report later. The testsuite the testcases will be added to for the specific 
object will be created automatically by the object's id mentioned in the capter above. 

Next you only need to override the abstract method 'test()' with your own
test implementation. 

Here's an example from the demo code given with this project in the package: `usageDemoClasses`

	public class PalindromeChecker extends DefaultReportSubject
	{
		public PalindromeChecker(ReportedClass testSubject, String testName)
		{
			super(testSubject, testName);
		}
		
		@Override
		protected void test()
		{
			for(String testedString: ((SomeClassToCheck) testSubject).getSomeStringArr())
			{
				String reversedString = reverseString(testedString);
				
				if(!reversedString.equals(testedString.toLowerCase()))
				{
					String msg = "someString '"+testedString
					+"' is not a palindrome";
		
					addTestCase(new FailureTestCase(msg));
				}
			}
		}
	...
	}

In case the test fails, use the `addTestCase(...)` method to add a testcase of choice to the suite. 
The testcase name will be set automatically.

### create an observer instance

This step should take place in the `main()`: 

`ReportObserver reportObserver = new DefaultReportObserver();`

Here the testcases will be collected later.

### register the observer with the testing class

Again in `main()` :

`palindromeCheck.registerReportObserver(reportObserver);`

If you've got more tests to cover, and therefore more testing classes,
just register them with the same observer instance, and the tests will end up in the same
testreport later on.

### run the tests
... in `main()` : 

`palindromeCheck.runTest();`

### create a report file

Here's a default way using `ReportProperties`:

`ReportProperties reportProps = new ReportProperties("./src/main/resources/report.properties");`

    JUnitXmlReportCreator reporter;
		
    try
    {
        reporter = new JUnitXmlReportCreator(reportProps);
        reporter.createJUnitReport(reportObserver.getTestSuiteMap());
    }
    catch (InvalidReportFileFormat e)
    {
        logger.error(e.getMessage());
    }