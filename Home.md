Welcome to the expected-value-baseline wiki!

This class library can be used as-is or extended for your personal needs. It allows you to baseline expected values in your tests. Each test is represented by a properties file in the cache, where you can add property/value pairs that represent the values you want to test against the actual values to detect when they change. The first time you run the test it will fail, but it will cache the actual values as the expected values, since they don't already exist in the cache. On the second pass the tests will pass since now the baseline value in the cache matches the actual result observed when the test runs. At some point the test might fail because the value has changed. If the change is expected, you can delete the properties file for the test (the file matching the method name) and the new value will then be cached as the expected value. Of course, if the test failed and it due to a problem that needs to be corrected, no change is required and the test will continue reporting failures until the values match again.

# How To Use It

You have two choices - you can copy the class library into your project and use it, or you could copy the Jar file and reference it as a dependency. To reference as a dependency you can copy the jar to a resources directory, then add the dependency to your POM file, something like:

        <dependency>
            <groupId>org.example</groupId>
            <artifactId>baseline-automation</artifactId>
            <version>1.0-SNAPSHOT</version>
            <scope>system</scope>
            <systemPath>${project.basedir}/src/main/resources/baseline-automation.jar</systemPath>
        </dependency>


Notice that in the before method, we can define the path to the directory where we want to store the cached values. Make sure this is pointing to a directory that actually exists on your project. You might want to move the verifyValue() method to a utility or base class that can be shared across your tests.

The project includes a sample test demonstrating how you might use it in test methods.
