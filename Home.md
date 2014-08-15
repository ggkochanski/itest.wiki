# Java ITest Framework Wiki

### [[Maven Project Configuration]]
### [[Execute ITest in JUnit]]
### [[ITest Definition Syntax]]
### [[ITest Usage Examples]]
 * [[example1 - Simple|ITest Examples#simple-example]]
 
 Simple example, shows basic usage of **@ITest** annotatations.
 * [[example2 - Interface Usage|ITest Examples#interface-example]]

 Presents 3 ways of dealing with interface: dynamic proxy, **@ITestFieldClass** annotation, and class name in init data specification.
 * [[example3 - Reuse Test Data|ITest Examples#reuse-test-data-example]]

 Shows how to re-use **@ITest** definitions. Useful when initialization of method invocation requires many parameters to be set. 
 * [[example4 - Collection|ITest Examples#collection-example]]

 Working with Arrays, Collections and Maps.
 * [[example5 - Data Definitions in external Files|ITest Examples#data-provider-example]]

 Shows how to work with entity test data examples, and how to composite test data - **@ITestRef**(useClass=..., assign=...)

### ITest Configuration Flexibility
 **ITest** _is not to solve all possible usage scenarios, is rather a solution you can easily adopt to your needs._ 

[ITestConfig](../blob/master/itest-engine/src/main/java/org/itest/config/ITestConfigImpl.java#L44) defines elements, **ITest** is build of. 
 * [ITestObjectGenerator](../blob/master/itest-iface/src/main/java/org/itest/generator/ITestObjectGenerator.java) is the heart of the system. It generates object from _Type_, and initial (e.g. inline) parameters.

            Object generate(Type type, ITestParamState initParam, Map<String, Type> itestGenericMap, ITestContext itestContext);
Currently there are two implementations/policies available: [ITestDeclarativeObjectGeneratorImpl](../blob/master/itest-engine/src/main/java/org/itest/impl/ITestDeclarativeObjectGeneratorImpl.java) (_default_) and voracious [ITestRandomObjectGeneratorImpl](../blob/master/itest-engine/src/main/java/org/itest/impl/ITestRandomObjectGeneratorImpl.java) which creates instance of every field it finds. It will die with _Stack Overflow_ on self instance in constructor if you don't overwrite for them

                    protected Object newInstance(Class<?> clazz, ITestContext iTestContext, Type... typeActualArguments) {

 
### Future, plans and expectations....
* Multilayer test execution: Code structure, test spring context, production spring context, web layer, etc.
 * You are using the same data definitions in every layer,
 * Layer approach differences are independent of data (or nearly independent), you have to create Layer Adapter mechanism, which gives you access to selected data transmission protocol.
* Test data as a validation extension to a library. 
 * Simple mechanism, which allows you to perform library verification for given test data, e.g. 


                    $ java -jar itest-1.0.0.jar verify libx-itest-1.0.0.txt libx-1.0.0.jar
                    Verification OK
