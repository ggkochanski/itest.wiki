## To execute ITests in junit:

1. Prepare execution config, e.g.:

        ITestConfigImpl iTestConfigImpl = new ITestConfigImpl();

At the beginning you can start with default [ITestConfigImpl](../blob/master/itest-engine/src/main/java/org/itest/config/ITestConfigImpl.java). All implementations used by the itest-engine are here. You can use it to provide your specific implementations, e.g. to extend [ITestValueConverterImpl](../blob/master/itest-engine/src/main/java/org/itest/impl/ITestValueConverterImpl.java)

2. Prepare executor, e.g.:

        ITestExecutor executor = ITestExecutorUtil.buildExecutor(iTestConfigImpl);

3. Perform tests, e.g. for SimpleExample and InterfaceExample classes:

        String failedResult = executor.performTestsFor(SimpleExample.class, InterfaceExample.class);

[ITestExecutor] scans provided classes for [@ITests](../blob/master/itest-annotation/src/main/java/org/itest/annotation/ITests.java) annotations, and performs tests.

4. Verify that failedResult is empty:

        Assert.assertEquals("", failedResult);

## JUnit class example:
* [ITestExecutorTest](../blob/master/itest-engine/src/test/java/org/itest/test/ITestExecutorTest.java).