# Java Inline Test Framework Wiki

1. [[Maven Project Configuration]]
2. [[Execute ITest in JUnit]]
3. [[ITest Definition Syntax]]
4. [[ITest Examples]]
 * [[example1 - Simple|ITest Examples#simple-example]]
 
 Simple example, shows basic usage of **@ITest** annotatations.
 * [[example2 - Interface Usage|ITest Examples#interface-example]]

 Presents 3 ways of dealing with interface: dynamic proxy, **@ITestFieldClass** annotation, and class name in init data specification.
 * [[example3 - Reuse Test Data|ITest Examples#reuse-test-data-example]]

 Shows how to re-use **@ITest** definitions. Useful when initialization of method invocation requires many parameters to be set. 
 * [[example4 - Collection|ITest Examples#collection-example]]

 Working with Arrays, Collections and Maps.
 * [[example5 - Data Definitions in external Files|ITest Examples#data-provider-example]]

 Shows how to work with entity test data examples, and how to composite test data - **@ITestRef**(useClas=..., assign=...)