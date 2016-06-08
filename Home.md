### Welcome to the jUnitXmlReporter wiki

This tool can be used to run tests on objects, collect the resulting testcases in 
testsuites associated with theses objects and create a JUnit report file of the results,
that Jenkins can properly display.

### XML report format

The following testcase types are supported:
* failure
* error
* skipped
* system-out

Here's an example for two testcases, run on a collection of values in two Objects of the same class.
The general format of this report will be:

    <?xml version="1.0" encoding="UTF-8"?>
	  <testsuites xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="https://svn.jenkins-ci.org/trunk/	hudson/dtkit/dtkit-format/dtkit-junit-model/src/main/resources/com/thalesgroup/dtkit/junit/model/xsd/junit-4.xsd" name="YourApplicationName">
		<testsuite name="yourNameOfASubjectToTest" errors="0" failures="2" tests="2" skipped="0">
		  <testcase name="aTestcaseYouName">
		    <failure>
		      some value 'collectionElementX' fails the test, 
		      some value 'collectionElementY' fails the test
		    </failure>
		  </testcase>
		  <testcase name="anotherTestcaseYouName">
		    <failure>
		      some value 'collectionElementZ' fails another test
		    </failure>
		  </testcase>
		</testsuite>
		<testsuite name="yourNameOfAnotherSubjectToTest" errors="0" failures="1" tests="2" skipped="0">
		  <testcase name="aTestcaseYouName">
		    <system-out>
		      passed successful
		    </system-out>
		  </testcase>
		  <testcase name="anotherTestcaseYouName">
		    <failure>
		      some value 'collectionElementZ' fails another test, 
		      some value 'collectionElementX' fails another test
		    </failure>
		  </testcase>
		</testsuite>
	</testsuites>

