# ITest Definition Syntax is based on annotations

e.g.

    @ITests(@ITest(init = "A:[3,16]", verify = "R:19"))
    public int sum(int a, int b) {
        return a + b;
    }

* [@ITests](../blob/master/itest-annotation/src/main/java/org/itest/annotation/ITests.java) is a contener for an array of [@ITest](../itest-annotation/src/main/java/org/itest/annotation/ITest.java) elements.

* [@ITest](../blob/master/itest-annotation/src/main/java/org/itest/annotation/ITest.java) is a test definition, and cosists of:
 * name - optional, used for pointing [#Reference Data Definition]
 * initRef - collection of [@ITestRef](../blob/master/itest-annotation/src/main/java/org/itest/annotation/ITestRef.java), reuse test initial data from other [@ITest](../blob/master/itest-annotation/src/main/java/org/itest/annotation/ITest.java)s.
 * init - test initial data definition, by default in simplified json format (to use different implement [ITestParamParser](../blob/master/itest-iface/src/main/java/org/itest/param/ITestParamParser.java) and set it in [configuration](../blob/master/itest-engine/src/main/java/org/itest/config/ITestConfigImpl.java));
 * verify - test verification data definition, when empty verification is not performed.

# Data Definition Syntax
Test data definition consists any of **T** (Tested Object), **A** (Method Arguments) and **R** (Method result) definitions. 
* **T** (this) - Tested Object, object on which tests will be executed
e.g. if you want to inject someValue to someProperty in tested object you would make such definition:


        @ITests(@ITest(init="T:{someProperty:somevalue}"))
        void someMethod(){...
if you want to verify object's someProperty has someValue assigned after the [@ITest](../blob/master/itest-annotation/src/main/java/org/itest/annotation/ITest.java) execution, you describe it in _verify_ definition (syntax is the same):


        @ITests(@ITest(verify="T:{someProperty:somevalue}"))
        void someMethod(){...


* **A** (Method Arguments) - Method Arguments are provided as an array, e.g.:

        @ITests(@ITest(init="A:[0,bbb]"))
        void someMethod(int a,String b){...


* **R** (Method Result) - Method Result Object, used in _verify_ definition only.

# Reference Data Definition:

It is good practice to have one [@ITest](../blob/master/itest-annotation/src/main/java/org/itest/annotation/ITest.java) named, without _verify_ specified, used as a reference for other test definitions. [Reuse of Initial Data Example](https://github.com/ggkochanski/itest/blob/master/itest-engine/src/test/java/org/itest/test/example4/CollectionsExample.java#L42-L44).