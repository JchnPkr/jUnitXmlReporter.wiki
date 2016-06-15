### overview

Publishing test reports on Jenkins can be a little obfuscating. Especially if you don't
want to explicitly run JUnit tests in their classical form to assure your codes functionality,
but merely validate tests on datacontent or dependencies.

This tool can be used to run tests on objects data, collect the resulting testcases in 
testsuites associated with theses objects and create a JUnit report file of the results,
that Jenkins can display properly.

### XML report format

Here's an example for two testcases, run on a collection of values in two objects of the same class.
By using the default report observer implementation `DefaultReportObserver` the general format of this report will be:

    <?xml version="1.0" encoding="UTF-8"?>
	  <testsuites xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="https://svn.jenkins-ci.org/trunk/	hudson/dtkit/dtkit-format/dtkit-junit-model/src/main/resources/com/thalesgroup/dtkit/junit/model/xsd/junit-4.xsd" name="YourApplicationName">
		<testsuite name="yourNameOfASubjectToTest" errors="0" failures="2" tests="2" skipped="0">
		  <testcase name="aTestcaseYouName">
		    <failure>
		      the value of'collectionElementXsID' fails the test, 
		      the value of'collectionElementYsID' fails the test
		    </failure>
		  </testcase>
		  <testcase name="anotherTestcaseYouName">
		    <failure>
		      the data in 'collectionElementXsID' fails in another test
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
		      the data in 'collectionElementZsID' fails in another test, 
		      the data in 'collectionElementXsID' fails in another test
		    </failure>
		  </testcase>
		</testsuite>
	</testsuites>

As you can see, failed testcases of the same type in the same testsuite will be appended.

However, the default implementations of the observer, subject, testcase and testsuite classes
can easily be exchanged with your own implementations to alter the report format. 

The following testcase types are supported by default:
* failure
* error
* skipped
* system-out